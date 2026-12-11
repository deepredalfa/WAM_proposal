# WAM Mentor Log App: Solution Approach and Cost Projection Analysis
---
***Prepared By:***
Alfred Johnson,
Lead Azure Data Engineer,
Tata Consultancy Services


## 1. Purpose of the document

This document provides the solution approach and cost projection analysis for the WAM Mentor Log App.

The WAM Mentor Log App is a cloud-native web portal built on Azure managed services and open-source technologies. Azure provides hosting, security, networking, monitoring, and operational management, while open-source components such as PostgreSQL, Node.js, Next.js and OpenID Connect support the application, data, and authentication layers.

This document outlines the proposed architecture and estimates the Azure infrastructure costs required to deploy and operate the solution.


Three rules shape the solution:

1. **Users sign in with their Gmail (Google) account.** There is no Entra External ID tenant and the app never sees or stores a user password.
2. **The app itself authenticates to Azure with managed identities only.** There are no connection-string passwords, SMTP passwords or storage keys.
3. **Key Vault holds no user passwords and no database password.** It holds only two application secrets: the Google OAuth client secret and the session-signing key (Section 4).

| Layer | Open-source technology | Azure service that runs or hosts it |
|---|---|---|
| Database | PostgreSQL | Azure Database for PostgreSQL Flexible Server |
| App framework | Next.js on Node.js | Azure App Service (Linux) |
| Data access | `node-postgres` (`pg`) with plain, parameterised SQL. **No ORM.** | (in app code) |
| Schema migrations | `node-pg-migrate` (plain SQL migration files) | Run at app start-up under a separate migration identity |
| Background jobs | In-app scheduler (database-driven, started from Next.js `instrumentation.ts`) | Runs inside Azure App Service (Prod, Always On) |
| Authentication | Auth.js with the Google provider (OpenID Connect) | Google sign-in; no Azure identity service for end users |
| Email | Azure Communication Services Email API | Azure Communication Services Email |
| Telemetry | OpenTelemetry | Application Insights / Log Analytics |
| Infrastructure as code | Script run once by hand (Bicep or OpenTofu, to be decided); no pipeline | Azure Resource Manager |
| CI/CD | GitHub Actions, application deployment only | Azure via OIDC federation |

Design choices:

- **PostgreSQL stays the database.** Managed backups, patching and point-in-time restore, and portable (`pg_dump` / restore anywhere).
- **No ORM.** The app uses `pg` with parameterised queries (`$1, $2, ...`) kept in one small data-access module. Migrations are versioned `.sql` files. This means less abstraction and fewer dependencies. The trade-off is that developers write and review SQL by hand, and type safety is up to the team (for example a thin typed wrapper or zod validation on results).
- **App Service instead of Container Apps.** No images, registry or WAF container to patch, and it costs less. App Service can still run a Docker image later.
- **Scheduled jobs inside the app, no Azure Functions.** The jobs are mentor reminders, overdue-log digests, supervisor notification retries and daily digests (Section 3), report refresh and clean-up. They run in the Next.js app itself:
  - **Start-up:** the scheduler starts in `instrumentation.ts` (Node runtime) and ticks every 60 seconds. It needs no extra library.
  - **Timetable:** a `job_schedule` table stores each job's interval or daily time (Australia/Sydney), `next_run_at`, and its last run, status and error.
  - **No double or missed runs:** on each tick the app claims due jobs with one atomic statement: `UPDATE job_schedule SET next_run_at = <next> WHERE job_name = $1 AND next_run_at <= now() RETURNING *`. Only one process can win the claim, even during a deploy or with two instances. A job missed during a restart runs on the next tick.
  - **Safe to repeat:** jobs are idempotent. Outbox rows are claimed with `FOR UPDATE SKIP LOCKED`, and digests record what they have sent, so a repeated run never sends an email twice.
  - **Limits:** each job has a batch size and a time budget, so it does not starve web requests on the shared plan.
  - **Admin page:** shows each job's last run and status, with a "run now" button.

  This removes the Functions apps, their storage account, a subnet, a managed identity and a deployment step. The trade-offs are that jobs share CPU with web requests and run under the app's database role (Section 9).
- **Standard protocols at the edge.** Sign-in is OIDC. The small `@azure/identity` library is the only Azure-specific code, used to get managed-identity tokens for PostgreSQL and Communication Services.
- **Shared hosting for Dev and Prod.** One App Service plan (B1) runs both the Prod and Dev apps, and one PostgreSQL server holds a separate database for each environment. This keeps the monthly cost low; the trade-offs are listed in Section 9.
- **Reporting in PostgreSQL.** Admin reports (logs per mentor or month, approval turnaround, overdue counts) use indexed queries and a few materialized views that the in-app scheduler refreshes. No separate analytics engine is needed at this scale. DuckDB was assessed for reporting and is kept as a future option only (Section 9).

---

## 2. Architecture

```
 Mentees / Mentors / Approvers / Admins (Gmail accounts)
              |
              v
   Azure Front Door Standard  (TLS, custom domain, WAF custom rules)
              |   only AzureFrontDoor.Backend + X-Azure-FDID allowed
              v
   Azure App Service B1 (Linux, Node 24): Prod and Dev apps on one plan
   Next.js web + API, Auth.js (Google), in-app job scheduler
   system-assigned managed identity
       |          |             |              |                 |
       | OIDC     | token via   |              | Key Vault       | token via
       v          v managed id  v              v reference       v managed id
    Google     ACS Email      App Insights   Key Vault        PostgreSQL Flexible Server
   (sign-in)   (send mail)    /Log Analytics (Google client   (private VNet access,
                                              secret +        Entra token auth, no password,
                                              session key)    geo-redundant backup;
                                                              databases wam_prod + wam_dev)
```

Region: **Australia East (Sydney)**. Database backups are geo-redundant to Australia Southeast (Melbourne). All WAM data (users, logs, audit trail) lives in Australia. Only the sign-in handshake (Google account authentication) happens with Google.

Environments: **Dev** and **Prod** run as separate apps that share infrastructure, in one resource group and one subscription:

- **One App Service plan (B1 Linux) with two apps**, `wam-prod` and `wam-dev`. Dev has Always On turned off, so it unloads when idle and frees memory for Prod. Dev is not behind Front Door, so its access restrictions allow only TCS and WAM IP ranges.
- **One PostgreSQL Flexible Server with two databases**, `wam_prod` and `wam_dev`. Both run the same migrations. `CONNECT` is revoked from `PUBLIC` on each database. Prod identities can connect only to `wam_prod`, and Dev identities only to `wam_dev`. The server-level Entra admin is limited to a WAM admin group.
- **One VNet** with an App Service integration subnet (shared by both apps on the plan) and a link to the PostgreSQL private DNS zone.
- Each environment keeps its own managed identities and its own Google OAuth client. Prod deployments need manual approval, and resource locks protect the Prod app and the database server.
- **Connection budget:** B1ms allows about 50 connections. Fix the `pg` pool sizes: Prod app 10 (including scheduled jobs), Dev app 5, migrations 1 (only while the app is starting).

Runtime: **Node 24 LTS** (supported until April 2028). Node 20 reached end of life in April 2026.

---

## 3. Users, roles and approval workflow

Roles live in the `app_user` table (email, role, status). Next.js middleware checks the role on every request.

| Role | Can do |
|---|---|
| **Mentor** | Create and edit own log entries, submit them for approval |
| **Approver** (separate role, as WAM requires) | Review, approve or reject (with comment) the logs of assigned mentors; cannot approve own entries |
| **Admin** (WAM staff) | Manage users, assignments, reports, system settings |

Workflow: `Draft -> Submitted -> Approved | Rejected (with comment) -> Resubmitted`. Every transition is written to an append-only audit table (who, when, from state, to state). A database constraint blocks self-approval.

**Supervisor notifications:**

The app emails the supervisor (the assigned approver) when a mentor submits a log entry for approval. This module is part of the log application, not a separate service.

1. **Trigger:** the `Draft -> Submitted` and `Rejected -> Resubmitted` transitions. Saving a draft sends nothing.
2. **Recipients:** the approver or approvers assigned to that mentor.
3. **Each supervisor chooses how they are notified.** A `notification_pref` table (`user_id`, `mode` = `immediate` or `digest`, `digest_hour`) stores the choice. The default is immediate. Supervisors change it on a "My settings" page, and admins can override it.
4. **Transactional outbox:** the database transaction that records the state change and the audit row also inserts a row into `notification_outbox` (`recipient`, `template`, `payload`, `status`, `attempts`, `created_at`, `sent_at`). A notice can never be lost, and a rolled-back submission never produces one.
5. **Immediate mode:** after the commit, the app sends the email through the Communication Services Email SDK (`@azure/communication-email`) with its managed identity, then marks the outbox row as sent.
6. **Retries and digests:** the in-app scheduler runs this job every 5 minutes. It claims pending rows with `SELECT ... FOR UPDATE SKIP LOCKED`, so an email is never sent twice.
   - It retries failed immediate sends with backoff, up to a maximum number of attempts.
   - At each digest supervisor's chosen hour, it combines their pending rows into one email.
   - Sent rows older than 90 days are purged.
7. **Content:** only a minimal notice. It says that a log entry was submitted for review, and gives the entry reference number, the submission date, the number of entries (for digests) and a link to the portal. **The email contains no personal or classified information**: no mentor name, no log text and no mentee details. Recipients' Gmail mailboxes are outside Australia, so the supervisor signs in to the portal to see the entry.

**Sign-in rules (enforced in the Auth.js sign-in callback):**

1. Google must return `email_verified = true`.
2. The email must match an `app_user` row with status `active`. Unknown Gmail accounts are rejected, so being able to log in with Google is not enough.
3. Sessions are short-lived, signed with the Key Vault session key, and use secure, HTTP-only, same-site cookies.

**Onboarding mentors:**

1. An admin uploads a CSV of mentor Gmail addresses (or adds them one at a time) on an admin page. Rows are inserted into `app_user` with a role.
2. The app sends an invitation email through Communication Services with the app link.
3. The mentor clicks "Sign in with Google", the app matches the verified email, and the first-login screen shows a short guide.
4. Mentors who leave are set to `disabled` by an admin.

**Limits of Gmail sign-in:** WAM cannot enforce 2-step verification on personal Gmail accounts, cannot see whether an account was compromised, and cannot force a Google password reset. Mitigations: invite-only access, short sessions, the audit trail, and encouraging mentors to turn on Google 2-Step Verification in the welcome email. Google Workspace for Nonprofits accounts would give WAM more control if it ever wants it.

### Business scenarios

Flow diagrams for both scenarios are in [`diagrams/business_flows`](diagrams/business_flows/README.md). Interactive versions: [Scenario 1](https://deepredalfa.github.io/WAM_proposal/diagrams/business_flows/scenario-1-mentor-log-entry.html), [Scenario 2](https://deepredalfa.github.io/WAM_proposal/diagrams/business_flows/scenario-2-supervisor-review.html).

**Scenario 1: a mentor records a log entry**

1. The mentor signs in to the WAM Log portal with their Gmail account (Google sign-in; the email must be on the `app_user` allow-list).
2. The mentor fills in the required fields of a new log entry. File attachments are not supported; the entry is form fields only.
3. The mentor can **save** the entry as a draft and come back to it later. Saving a draft sends no email.
4. When the entry is complete, the mentor **submits** it for approval. The app validates the fields and stores the entry in the Azure PostgreSQL database (`wam_prod`). In the same transaction it writes the status change (`Draft -> Submitted`) to the audit table and queues a notification in the outbox.
5. The app notifies the mentor's assigned supervisor. The supervisor's own preference decides the timing:
   - **Immediate:** the email is sent straight after the submission.
   - **Daily digest:** the submission is included in one summary email at the supervisor's chosen hour.
6. The email is a minimal notice: entry reference, submission date and a link to the portal. It contains **no personal or classified information** (no mentor name, no log text).

**Scenario 2: a supervisor reviews and approves entries**

1. The supervisor receives the notification email (immediate or digest) and follows the link, or opens the portal directly.
2. The supervisor signs in with their Gmail account. The app checks their role (Approver) on the server.
3. The supervisor opens the entry and either:
   - **approves** it (`Submitted -> Approved`), or
   - **rejects** it with a comment explaining why (`Submitted -> Rejected`). The mentor can correct and resubmit it, which notifies the supervisor again.

   Supervisors cannot approve their own entries; a database constraint blocks this. Every decision is written to the audit table with who, when and the comment.
4. Supervisors also have a **dashboard** listing the entries of the mentors assigned to them (admins see all mentors). They can:
   - filter by **mentor**;
   - filter by **status**: Submitted (awaiting approval), Approved or Rejected;
   - sort by date and open any entry to see its details and approval history.

   The dashboard reads directly from PostgreSQL, using indexes on mentor, approver, status and date, so it stays fast at the expected volume (a few hundred entries a day).

---

## 4. Security

### Identity and secrets model

| Access | Method | Stored password? |
|---|---|---|
| End user to app | Google OIDC sign-in plus `app_user` allow-list | No (Google holds the password) |
| App Service to PostgreSQL | Managed identity, Entra access token used as the password at connect time | No |
| App to Communication Services | Managed-identity token | No |
| App Service to Key Vault | Managed identity, Key Vault references | No |
| GitHub Actions to Azure | OIDC federated credential | No |
| Migration step (app start-up) to PostgreSQL | User-assigned managed identity, schema owner on its own database only | No |
| **Key Vault contents** | Google OAuth client secret, session-signing key | These are application secrets, not user passwords |

The Google client secret is the one unavoidable shared secret in this design. It is rotated through Key Vault and Google Cloud console.

### Controls

- **Edge:** Front Door Standard WAF **custom rules only**: rate limiting, geo-filter (Australia), IP rules.
  - Standard has **no Microsoft-managed OWASP rule set**. Front Door Premium (about $330/month base) does, but it is far over budget.
  - Bot protection is also Premium-only. WAM's requirements list it under Standard, so confirm this in the Azure Pricing Calculator before sign-off.
  - WAF custom rules are included in the Front Door Standard base fee.
- **Bypass protection:** App Service access restrictions allow only the `AzureFrontDoor.Backend` service tag plus a matching `X-Azure-FDID` header. The SCM/Kudu deployment site stays reachable so GitHub-hosted runners can deploy, but basic-auth publishing credentials are disabled, so only Entra/OIDC sign-in can deploy.
- **Application-level mitigations** (stand in for signature-based WAF rules): parameterised queries only (no string-built SQL; enforce with a lint rule and code review), React output encoding, strict Content-Security-Policy, schema validation of all input (for example zod), CSRF protection, and OAuth `state`/PKCE (Auth.js default).
- **Database:** private access only (public access disabled), TLS enforced, Entra authentication only, app role limited to DML on its own schema (no DDL); scheduled jobs run under the same app role. Migrations run at app start-up under a separate user-assigned migration identity.
- **Key Vault:** RBAC mode, soft delete and purge protection.
- **Transport and platform:** HTTPS only, TLS 1.2+, FTP disabled.
- **Supply chain:** Dependabot (free) and `npm audit` in the build. CodeQL code scanning is free only for public repositories; a private repository needs paid GitHub Code Security (Section 8).

### RBAC (Azure resources)

| Who | Role | Scope |
|---|---|---|
| WAM admins | Owner | Subscription |
| TCS developers (guests, MFA enforced) | Contributor | Resource group |
| TCS lead | RBAC Administrator, limited by conditions to Key Vault Secrets User and Website Contributor | Resource group |
| GitHub Actions (OIDC), application deployment only | Website Contributor | Resource group |
| One-time infrastructure setup (run by hand) | WAM admin (Owner), or TCS lead with RBAC Administrator limited by conditions | Subscription / resource group |
| App Service managed identity | Key Vault Secrets User; PostgreSQL role for the app; permission to send on Communication Services | Key Vault, database, ACS |
| Support / auditors | Reader, Cost Management Reader | Resource group |

Dev and Prod now share one resource group, so the TCS developers' Contributor role also covers Prod resources. Prod is protected by resource locks on the Prod app and the database server, by manual approval of Prod deployments, and by database-level separation: TCS developer identities get no role in `wam_prod`.

---

## 5. CI/CD

CI is used **only to deploy the application**. The infrastructure is set up once, outside CI.

### One-time infrastructure setup (no pipeline)

- The infrastructure is the App Service plan and apps, PostgreSQL, VNet and private DNS, Front Door, Key Vault, Communication Services and the role assignments. It is created **once** by running a script by hand, from a laptop or Azure Cloud Shell. The script is re-run only when the infrastructure changes.
- It is run by a WAM admin (Owner), or by the TCS lead with RBAC Administrator limited by conditions, because Contributor alone cannot create the role assignments.
- A script is still worth having, rather than portal clicks: it keeps Dev and Prod identical, allows a rebuild after a disaster, and documents the setup for hand-over to WAM. The tool (Bicep or OpenTofu) is still to be decided (Section 9).

### Application deployment (GitHub Actions, GitHub-hosted runners)

On each change merged to `main`:

1. Builds the Next.js standalone bundle and runs the tests, lint and `npm audit`.
2. Logs in to Azure with OIDC (no stored secrets) and deploys to **Dev**.
3. Waits for manual approval, then deploys to **Prod**.
4. Health-checks `/api/health`. On the Basic tier recommended here (no deployment slots), a failed check triggers a redeploy of the last good version. With deployment slots (Standard tier or above) it swaps back instantly.

The pipeline only talks to the App Service deployment endpoint, never to the database, so no self-hosted runner is needed.

### Database migrations (at app start-up)

- The App Service startup command runs `node-pg-migrate up` before the web server starts.
- Migrations connect with a **user-assigned migration managed identity** that is attached to each app and owns the schema of its own database only. The running app keeps its system-assigned identity with DML rights only, so the two are kept apart.
- `node-pg-migrate` takes a database lock, so two starts at once cannot run the same migration twice.
- Migrations must be backward compatible so that a rollback to the previous build is safe. If a migration fails, the app does not start, and the health check in step 4 catches it.

---

## 6. Monthly cost estimate (USD, Australia East, approximate)

**Assumptions:** about 100 to 300 active users; up to a few hundred log entries a day; fewer than 20 GB web egress a month; fewer than 10,000 emails a month (including immediate supervisor notifications); database under 5 GB; Dev and Prod both 24x7 on shared infrastructure; no reserved instances (the grant does not cover them).

### Recommended Azure Services

One App Service plan B1 for both the Prod and Dev apps, one PostgreSQL server with separate Prod and Dev databases, no deployment slots.

| Item | Cost Projection (Low) per month in USD | Cost Projection (High) per month in USD |
|---|---:|---:|
| App Service plan B1 Linux (1 vCPU, 1.75 GB): Prod and Dev apps on one plan | 14 | 14 |
| Front Door Standard ($35 base plus requests and data transfer; 0.5M to 3M requests, 5 to 20 GB), WAF custom rules | 37 | 43 |
| PostgreSQL Flexible Server B1ms, 32 GB, geo-redundant backup: one server, databases `wam_prod` and `wam_dev` | 24 | 28 |
| Private DNS zone | 1 | 1 |
| Azure Communication Services Email ($0.25 per 1,000 plus $0.12 per GB; invites, reminders, supervisor notifications) | 1 | 3 |
| Key Vault Standard (two secrets, few operations) | 0 | 1 |
| Application Insights / Log Analytics (5 GB/month free; daily cap) | 0 | 8 |
| Azure Monitor alert rules (first 10 metric series free) | 0 | 3 |
| Azure DNS public zone (optional) | 1 | 1 |
| Google sign-in, managed identities, Defender free tier | 0 | 0 |
| **Total per month** | **about 78** | **about 102** |
| **Total per year** | **about 936** | **about 1,224** |

Mid-point: about **$90/month, $1,080/year**. With 10% GST: about $1,188/year. Headroom against the grant before GST: roughly 39% to 53%.

**Grant:** this estimate assumes an Azure grant of **$2,000 a year**. With GST, the high case comes to about $1,346, which is **within the grant**. Confirm the grant amount with WAM, and whether GST is paid from it.

**Price check (11 December 2026):** every line was validated against the Azure Retail Prices API (`prices.azure.com`), which is the price source behind the Azure Pricing Calculator. Prices are pay-as-you-go USD, Australia East, 730 hours a month:

| Meter | Unit price | Monthly |
|---|---|---:|
| App Service Basic Linux B1 / B2 | $0.019 / $0.037 per hour | $13.87 / $27.01 |
| PostgreSQL Flexible Server B1ms / B2s compute | $0.026 / $0.104 per hour | $18.98 / $75.92 |
| PostgreSQL Flexible Server storage | $0.138 per GB-month (32 GB) | $4.42 |
| PostgreSQL backup storage (beyond the free amount, which equals provisioned storage) | $0.095 per GB-month (LRS) | 0 to about 4 with geo-redundancy |
| Front Door Standard base fee | $35 per month | $35.00 |
| Front Door Standard, Australia: requests / to users / origin to Front Door | $0.0113 per 10,000 / $0.112 per GB / $0.08 per GB | 1.5 to 7 |
| Communication Services Email | $0.00025 per email + $0.00012 per MB | about $2.60 for 10,000 |
| Log Analytics ingestion | free first 5 GB, then $3.34 per GB | 0 to 8 |
| Key Vault Standard operations | $0.03 per 10,000 | under $0.10 |
| Private / public DNS zone | $0.50 per zone; $0.40 per million queries | about $0.50 each |
| Azure Monitor metric alerts | first 10 series free, then $0.10 each | 0 to 3 |

---

## 7. Cost levers

**Adopted in this estimate** (together these save about $36 to 55 a month compared with the earlier design of separate B2 Prod and B1 Dev plans, two PostgreSQL servers and Azure Functions):

- **Dev as a second app on the Prod plan** (saves about $14). Dev shares CPU and memory with Prod; Always On is off for Dev.
- **Prod on B1 instead of B2** (saves about $13). Both apps must fit in 1.75 GB together.
- **One PostgreSQL server with separate Dev and Prod databases** (saves $8 to 12 with a Dev stop/start schedule, or about $23 without one, and removes that schedule).
- **Scheduled jobs inside the app instead of Azure Functions** (saves about $1 to 5 a month, plus the function apps, storage account, subnet, managed identity and deploy step to run).

**Available if needed:**

- **Scale the plan up to B2** if Prod memory stays above 80% or CPU above 70% (about +$13 a month; a one-step change with no redeploy).
- **Move the Dev database to its own server** if WAM wants stronger isolation (about +$23 a month, or $8 to 12 with a stop/start schedule).
- **Locally redundant backup on Prod** if WAM accepts a lower disaster-recovery level (small saving).
- **Drop Front Door** and use App Service managed certificates plus IP restrictions (saves about $40, but loses the WAF and rate limiting). Not recommended.
- Reserved instances and savings plans are **not** covered by the grant.

---

## 8. Costs and conditions outside the grant

- Marketplace/third-party offers, reserved instances and support plans are excluded. Keep paid Defender plans off.
- **Google Cloud project for the OAuth client:** free. Needs a WAM-owned Google account, an OAuth consent screen set to "External" and published to production. It requests only the `openid`, `email` and `profile` scopes, which do not need Google's sensitive-scope verification, but the branding and privacy-policy URL must be provided.
- Log Analytics ingestion beyond the free 5 GB a month costs about $3.34/GB in Australia East. The daily cap limits this.
- Front Door Standard (Australia zone) charges about $0.11/GB for data sent to users, plus about $0.08/GB from the origin to Front Door. File attachments are not part of this design. Adding them later would raise this and need Blob storage with size limits.
- Credit does not roll over. When it runs out the subscription moves to pay-as-you-go. Set budget alerts **before** the first deployment.
- **GitHub:** Actions minutes for application deployment fit within GitHub's free monthly allowance. CodeQL code scanning on a **private** repository needs paid GitHub Code Security, which the Azure grant does not cover. Dependabot is free.

---

## 9. Risks and open items

1. **No signature-based WAF:**  Mitigated at application level; document in the security review. Hand-written SQL makes the parameterised-query rule more important: enforce it in code review and lint.
2. **Gmail accounts are outside WAM's control** (no enforced MFA, no central disable besides the `app_user` flag). See Section 4.
3. **Google dependency:** if Google sign-in is unavailable, nobody can log in. There is no fallback login by design.
4. **Managed-identity database login:** the Entra token for PostgreSQL expires (about 1 hour). The `pg` pool must fetch a fresh token for each new connection (password callback). Test this early.
5. **Communication Services with managed identity:** confirm the exact role needed to send email with an Entra token before relying on it.
6. **Basic-tier App Service** has no slots or autoscale; a bad deploy means a short outage. Acceptable for a non-critical log tool. Because Dev shares the plan, a Dev deploy restarts only the Dev app, but a Dev memory leak can still affect Prod (risk 11).
7. **Burstable PostgreSQL (B-series)** can throttle under sustained load. This is fine for this scale. If it becomes a problem, B2s costs about $76/month, roughly **$57/month more** than B1ms. That would bring the annual total to about $1,620 to $1,910 before GST. The high case would then exceed the grant once GST is added (about $2,100). Tune queries and indexes first.
8. **Dev environment exposure:** Dev is not behind Front Door, so keep its IP restrictions current.
9. **In-app scheduler:**
   - **Always On:** the scheduler runs only while the app is loaded, so Always On must stay enabled for Prod. Dev has Always On off, so Dev jobs run only while Dev is awake; use the admin "run now" button to test them.
   - **Shared CPU:** jobs share CPU and the database pool with web requests. Batch sizes and time budgets keep each run small.
   - **Database rights:** jobs run under the app's database role. The separate, more limited job role of the Functions design is lost.
   - **Double and missed runs:** the atomic `job_schedule` claim prevents both, through restarts, deploys and any future scale-out.
   - **Migrations:** GitHub-hosted runners cannot reach the private database, so migrations run at app start-up under the migration identity (Section 5) instead of from CI. They must stay backward compatible; a failed migration stops the app from starting and the health check catches it.
10. **Price accuracy:** unit prices were validated against the Azure Retail Prices API on 11 December 2026 (Section 6). The totals still depend on the usage assumptions; re-check them in the Azure Pricing Calculator before sign-off, and when prices change.
11. **Shared App Service plan (noisy neighbour):** Prod and Dev share 1 vCPU and 1.75 GB RAM. Heavy Dev testing or a Dev memory leak slows Prod. Mitigations: Always On off for Dev, alerts on plan memory and CPU, and scaling to B2 (about +$13/month) if Prod memory stays above 80% or CPU above 70%.
12. **Shared PostgreSQL server:** server restarts, maintenance and version upgrades affect Dev and Prod together. Dev load tests use the same burstable CPU credits that Prod depends on, so run them outside business hours. A point-in-time restore recovers the whole server to a new server, from which one database is copied back.
13. **Database connection limit:** B1ms allows about 50 connections across both databases. Keep the fixed pool sizes in Section 2 and alert on connection count.
14. **Email deliverability and limits:** the Azure-managed email domain has low sending limits. Supervisor notifications need a verified custom sending domain with SPF, DKIM and DMARC records so that Gmail does not mark them as spam. WAM must own or provide the domain.
15. **DuckDB for reporting (assessed, not adopted):**
    - DuckDB is not suitable as a layer between the app and PostgreSQL. It is an embedded, single-writer engine. App Service local disk is not shared between instances, and file locking on the `/home` network share is unreliable. All writes would still go to PostgreSQL, and a second copy of the data would sit outside the Entra authentication and audit trail. It would also use memory on the shared B1 plan.
    - At this scale (under 5 GB, a few hundred rows a day), PostgreSQL indexes and materialized views cover WAM's reports at no extra cost.
    - **Revisit** if reports become slow, need multi-year trends or must be shared with external analysts. The path then is a scheduled job using DuckDB (`@duckdb/node-api`) and its `postgres` extension. It reads through a read-only reporting role and writes Parquet snapshots to Blob storage, which would then be added. At low volume it can run in the in-app scheduler; if it grows, move it to a separate job host so it does not use the shared plan's memory. DuckDB extensions must be bundled with the app, because by default they download at runtime. Also check whether Azure PostgreSQL Flexible Server allows the `pg_duckdb` extension.
16. **Infrastructure-as-code tool (open item):** choose Bicep or OpenTofu for the one-time setup script. Bicep keeps no state file. OpenTofu is open source and portable, but its state file must be stored safely, for example in a small storage account (about $1 a month).

---

## 10. Answers to WAM's questions under this design

| # | Answer |
|---|---|
| Q1 Email for Azure access | Individual TCS corporate emails for each developer (no shared or personal accounts), MFA enforced on guest accounts. |
| Q2 Services | Front Door Standard, App Service, PostgreSQL Flexible Server, Key Vault, Application Insights/Log Analytics, Communication Services Email, VNet/Private DNS. Scheduled jobs run inside the app, so there is no Azure Functions or Storage account. No Container Apps, Container Registry or Entra External ID. End users sign in with Google. |
| Q3 Costs beyond grant | Estimated about $936 to 1,224/year before GST, and about $1,030 to 1,346 with GST, within a $2,000/year grant. This assumes Dev and Prod share one B1 App Service plan and one PostgreSQL server (Section 7). Exclusions are listed in Section 8. |
| Q4 Contributor sufficiency | Mostly. Contributor cannot create role assignments (app managed identity to Key Vault and Communication Services, the migration identity, and the GitHub deployment identity). The one-time infrastructure setup therefore needs a WAM admin (Owner) or the TCS lead with RBAC Administrator limited by conditions. The PostgreSQL Entra admin must also be set on the shared server. |
| Q5 Extra permissions | WAM registers resource providers: `Microsoft.Web`, `Microsoft.DBforPostgreSQL`, `Microsoft.Cdn`, `Microsoft.KeyVault`, `Microsoft.OperationalInsights`, `Microsoft.Insights`, `Microsoft.Communication`, `Microsoft.Network`. WAM (not TCS) owns the Google Cloud project and OAuth client and supplies the client ID and secret for Key Vault. No Entra External ID tenant or Microsoft Graph consent is needed. |
| Q6 Australian hosting | Yes for all WAM data: App Service, PostgreSQL and Key Vault in Australia East, backups to Australia Southeast, Communication Services data location set to Australia. Outside Australia there are only two things: the Google sign-in step, and notification emails delivered to users' Gmail mailboxes. Those emails carry no log text and no personal or classified information. |

---
