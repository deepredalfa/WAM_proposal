# WAM Mentor Log App: Azure Solution with Open-Source Services

Prepared: 25 Nov 2026 (revised: Google sign-in, no ORM, no job-queue library, managed identities only)
Builds on: `WAM-requirement.txt` (container-first) and `WAM-azure-native-solution-and-cost.txt` (Azure PaaS with Azure SQL)
Funding: USD $2,000/year Microsoft Azure nonprofit grant (about $167/month, first-party Azure services only)

> **Price caveat.** All prices are approximate USD pay-as-you-go list prices for Australia East. They come from the author's knowledge of Azure pricing and were **not** checked against the live Azure Pricing Calculator. Treat them as ±15% and verify every line before committing. Australian invoices may add 10% GST; confirm whether the grant covers it.

---

## 1. Approach

Run **open-source technology on managed Azure platform services**. Azure operates the infrastructure (patching, backups, TLS, scaling), and WAM keeps standard open-source software at the core: PostgreSQL, Node.js/Next.js, OpenID Connect and OpenTelemetry.

Three rules shape the design:

1. **Users sign in with their Gmail (Google) account.** There is no Entra External ID tenant and the app never sees or stores a user password.
2. **The app itself authenticates to Azure with managed identities only.** There are no connection-string passwords, SMTP passwords or storage keys.
3. **Key Vault holds no user passwords and no database password.** It holds only two application secrets: the Google OAuth client secret and the session-signing key (Section 5).

| Layer | Open-source technology | Azure service that runs or hosts it |
|---|---|---|
| Database | PostgreSQL | Azure Database for PostgreSQL Flexible Server |
| App framework | Next.js on Node.js | Azure App Service (Linux) |
| Data access | `node-postgres` (`pg`) with plain, parameterised SQL. **No ORM.** | (in app code) |
| Schema migrations | `node-pg-migrate` (plain SQL migration files) | Run from the CI pipeline |
| Background jobs | Azure Functions runtime (open source), timer trigger | Azure Functions (Consumption plan) |
| Authentication | Auth.js with the Google provider (OpenID Connect) | Google sign-in; no Azure identity service for end users |
| Email | Azure Communication Services Email API | Azure Communication Services Email |
| Telemetry | OpenTelemetry | Application Insights / Log Analytics |
| Infrastructure as code | OpenTofu or Terraform | Azure Resource Manager |
| CI/CD | GitHub Actions | Azure via OIDC federation |

Design choices:

- **PostgreSQL stays the database.** Managed backups, patching and point-in-time restore, and portable (`pg_dump` / restore anywhere).
- **No ORM.** The app uses `pg` with parameterised queries (`$1, $2, ...`) kept in one small data-access module. Migrations are versioned `.sql` files. This means less abstraction and fewer dependencies. The trade-off is that developers write and review SQL by hand, and type safety is up to the team (for example a thin typed wrapper or zod validation on results).
- **App Service instead of Container Apps.** No images, registry or WAF container to patch, and it costs less. App Service can still run a Docker image later.
- **Scheduled jobs in Azure Functions.** One timer-triggered function sends reminder emails, overdue-log digests and "awaiting approval" notices. It uses its own managed identity with limited database rights.
- **Standard protocols at the edge.** Sign-in is OIDC. The small `@azure/identity` library is the only Azure-specific code, used to get managed-identity tokens for PostgreSQL and Communication Services.

---

## 2. Architecture

```
 Mentees / Mentors / Approvers / Admins (Gmail accounts)
              |
              v
   Azure Front Door Standard  (TLS, custom domain, WAF custom rules)
              |   only AzureFrontDoor.Backend + X-Azure-FDID allowed
              v
   Azure App Service (Linux, Node 20)          Azure Functions (timer)
   Next.js web + API, Auth.js (Google)         reminder + digest jobs
   system-assigned managed identity            system-assigned managed identity
       |          |             |    \               |            |
       | OIDC     | token via   |     \ Key Vault    | token      | token
       v          v managed id  v      v reference   v            v
    Google     ACS Email      App Insights   Key Vault        PostgreSQL Flexible Server
   (sign-in)   (send mail)    /Log Analytics (Google client   (private VNet access,
                                              secret +        Entra token auth, no password,
                                              session key)    geo-redundant backup)
```

Region: **Australia East (Sydney)**. Database backups are geo-redundant to Australia Southeast (Melbourne). All WAM data (users, logs, audit trail) lives in Australia. Only the sign-in handshake (Google account authentication) happens with Google.

Environments: **Dev** and **Prod** as separate apps and separate PostgreSQL servers, in separate resource groups, one subscription. Each environment has its own managed identities and its own Google OAuth client. Prod deployments need manual approval.

---

## 3. Components and their purpose

| # | Component | Open source? | Purpose in this solution |
|---|---|---|---|
| 1 | **Azure Front Door Standard** | No (Azure service) | Public entry point. Terminates TLS with a free managed certificate on WAM's custom domain, absorbs network-level attacks at the edge, and hosts the WAF policy (rate limiting, Australia-only geo-filter, IP rules). Hides the App Service from direct internet access. |
| 2 | **Azure App Service (Linux, Node 20)** | Runs open-source Node.js | Hosts the Next.js app: the responsive UI and the API for logs, approvals and admin. Provides the managed OS, runtime patching and health checks. Its system-assigned managed identity is the app's only credential to Azure. |
| 3 | **Next.js (standalone build)** | Yes (MIT) | One codebase for the responsive UI and API. Server-side rendering keeps sessions and business rules on the server. |
| 4 | **Azure Database for PostgreSQL Flexible Server** | Yes (PostgreSQL) | System of record: users and roles, mentor/mentee assignments, log entries, approval states and the audit trail. Managed backups (7 to 35 days), point-in-time restore, automatic patching, private network access only, and **Entra token authentication so the app uses no database password**. |
| 5 | **node-postgres (`pg`) + hand-written SQL** | Yes (MIT) | Direct, parameterised database access without an ORM. Parameterised queries are the SQL-injection defence. |
| 6 | **node-pg-migrate** | Yes (MIT) | Versioned SQL migrations, run by the CI pipeline under a dedicated migration identity, never by the running app. |
| 7 | **Google sign-in (OIDC) via Auth.js** | Auth.js is open source (ISC); Google is the identity provider | Lets mentors, mentees, approvers and admins log in with their Gmail account. Google handles passwords and 2-step verification; WAM stores none. The app accepts only a **verified** Google email that already exists in WAM's `app_user` table (invite-only). |
| 8 | **`app_user` table (roles in the database)** | n/a | Source of truth for who may log in and what they can do (`mentor`, `mentee`, `approver`, `admin`, plus an active/disabled flag). Replaces identity-provider roles. Disabling a row instantly blocks access. |
| 9 | **Azure Functions (Consumption, timer trigger)** | Runtime is open source | Runs scheduled jobs: reminder emails, overdue-log digests, "log awaiting approval" notices. Keeps background work off the web app. Has its own managed identity with a limited database role. |
| 10 | **Storage account (Functions runtime)** | No | Required by Azure Functions for its state. Access uses the Functions identity (no account key in settings where supported). |
| 11 | **Azure Communication Services Email** | No (Azure service) | Sends invitation, reminder and approval emails from a WAM domain with SPF/DKIM. The app and Functions call it with a **managed-identity token**, so there is no SMTP password. |
| 12 | **Azure Key Vault** | No | Holds only the **Google OAuth client secret** and the **session-signing key**. App Service reads them through a managed identity and Key Vault references. **No user passwords and no database password are stored here.** |
| 13 | **Managed identities (system-assigned)** | No | Passwordless access: App Service and Functions to Key Vault, PostgreSQL and Communication Services. CI uses a separate federated identity. |
| 14 | **Virtual Network, delegated subnets, Private DNS zone** | No | Keeps PostgreSQL off the public internet. App Service and Functions reach it through regional VNet integration. |
| 15 | **Application Insights + Log Analytics** | Uses OpenTelemetry (open source) | Collects traces, logs and metrics from the app. Powers dashboards and alerts. A daily ingestion cap (about 0.5 GB) prevents surprise bills. |
| 16 | **Azure Monitor alerts + Cost Management budgets** | No | Alerts on 5xx rate, response time, database CPU/storage and failed jobs. Budget alerts at 50/80/100% protect the grant. |
| 17 | **GitHub Actions (OIDC to Azure)** | Workflows are portable | Builds, tests, scans and deploys with no stored Azure secrets. Runs migrations and gates Prod behind manual approval. |
| 18 | **OpenTofu / Terraform** | Yes (OpenTofu is MPL; Terraform uses the BSL licence) | Provisions all infrastructure repeatably so Dev and Prod match and can be rebuilt. |
| 19 | **Dependabot + CodeQL** | CodeQL is free for public repos or with GitHub code security | Dependency and static code scanning in CI. |
| 20 | **Azure DNS (optional)** | No | Hosts WAM's DNS zone for the custom domain and email records, if WAM does not manage DNS elsewhere. |
| 21 | **Microsoft Defender for Cloud (free tier)** | No | Free security posture recommendations. Paid plans stay off. |
| 22 | **Microsoft Entra ID (existing WAM tenant)** | No | **Not used for end users.** It remains the home of WAM staff and TCS guest accounts for Azure access (RBAC), and of the managed identities. |

---

## 4. Users, roles and approval workflow

Roles live in the `app_user` table (email, role, status). Next.js middleware checks the role on every request.

| Role | Can do |
|---|---|
| **Mentor** | Create and edit own log entries, submit them for approval |
| **Approver** (separate role, as WAM requires) | Review, approve or reject (with comment) the logs of assigned mentors; cannot approve own entries |
| **Admin** (WAM staff) | Manage users, assignments, reports, system settings |

Workflow: `Draft -> Submitted -> Approved | Rejected (with comment) -> Resubmitted`. Every transition is written to an append-only audit table (who, when, from state, to state). A database constraint blocks self-approval.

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

---

## 5. Security

### Identity and secrets model

| Access | Method | Stored password? |
|---|---|---|
| End user to app | Google OIDC sign-in plus `app_user` allow-list | No (Google holds the password) |
| App Service to PostgreSQL | Managed identity, Entra access token used as the password at connect time | No |
| Functions to PostgreSQL | Its own managed identity, limited role | No |
| App / Functions to Communication Services | Managed-identity token | No |
| App Service to Key Vault | Managed identity, Key Vault references | No |
| GitHub Actions to Azure | OIDC federated credential | No |
| CI migration step to PostgreSQL | Federated identity with schema-owner rights | No |
| **Key Vault contents** | Google OAuth client secret, session-signing key | These are application secrets, not user passwords |

The Google client secret is the one unavoidable shared secret in this design. It is rotated through Key Vault and Google Cloud console.

### Controls

- **Edge:** Front Door Standard WAF **custom rules only**: rate limiting, geo-filter (Australia), IP rules.
  - Standard has **no Microsoft-managed OWASP rule set**. Front Door Premium (about $330/month base) does, but it is far over budget.
  - Bot protection is also, as far as the author knows, Premium-only. Verify, because `WAM-requirement.txt` lists it under Standard.
- **Bypass protection:** App Service access restrictions allow only the `AzureFrontDoor.Backend` service tag plus a matching `X-Azure-FDID` header. The SCM/Kudu site is restricted or disabled.
- **Application-level mitigations** (stand in for signature-based WAF rules): parameterised queries only (no string-built SQL; enforce with a lint rule and code review), React output encoding, strict Content-Security-Policy, schema validation of all input (for example zod), CSRF protection, and OAuth `state`/PKCE (Auth.js default).
- **Database:** private access only (public access disabled), TLS enforced, Entra authentication only, app role limited to DML on its own schema (no DDL), reminder job role limited to the tables it needs. Migrations run under a separate CI identity.
- **Key Vault:** RBAC mode, soft delete and purge protection.
- **Transport and platform:** HTTPS only, TLS 1.2+, FTP disabled.
- **Supply chain:** Dependabot and CodeQL in CI.

### RBAC (Azure resources)

| Who | Role | Scope |
|---|---|---|
| WAM admins | Owner | Subscription |
| TCS developers (guests, MFA enforced) | Contributor | Resource group |
| TCS lead | RBAC Administrator, limited by conditions to Key Vault Secrets User and Website Contributor | Resource group |
| GitHub Actions (OIDC) | Website Contributor | Resource group |
| App Service managed identity | Key Vault Secrets User; PostgreSQL role for the app; permission to send on Communication Services | Key Vault, database, ACS |
| Functions managed identity | PostgreSQL job role; permission to send on Communication Services | Database, ACS |
| Support / auditors | Reader, Cost Management Reader | Resource group |

---

## 6. CI/CD

1. OpenTofu/Terraform provisions the infrastructure (plan on pull request, manual apply approval for Prod).
2. GitHub Actions logs in with OIDC, builds the Next.js standalone bundle, runs tests, Dependabot and CodeQL.
3. Deploys to Dev, then waits for approval before Prod.
4. Runs `node-pg-migrate` as a pipeline step under the migration identity before the new version starts. Migrations must be backward compatible so a rollback is safe.
5. Deploys the Functions app.
6. Health-checks `/api/health`. On the lean tier a failed check triggers a redeploy of the last good version. With deployment slots (higher tier) it swaps back instantly.

---

## 7. Monthly cost estimate (USD, Australia East, approximate)

**Assumptions:** about 100 to 300 active users; up to a few hundred log entries a day; fewer than 20 GB web egress a month; fewer than 5,000 emails a month; database under 5 GB; 24x7 Prod; Dev PostgreSQL stopped outside working hours; no reserved instances (the grant does not cover them).

### Tier 1: Lean (recommended)

Prod on App Service B2, Dev on B1, no deployment slots.

| Item | Low | High |
|---|---:|---:|
| App Service plan B2 Linux (2 vCPU, 3.5 GB): Prod | 28 | 32 |
| App Service plan B1 Linux: Dev | 13 | 16 |
| Front Door Standard (base about $35 plus requests/egress), WAF custom rules | 38 | 48 |
| PostgreSQL Flexible Server B1ms, 32 GB, geo-redundant backup: Prod | 22 | 28 |
| PostgreSQL Flexible Server B1ms, 32 GB: Dev (stopped off-hours; storage still billed) | 8 | 12 |
| Azure Functions Consumption (timer jobs; free monthly grant) | 0 | 1 |
| Storage account for Functions | 1 | 3 |
| Private DNS zone | 1 | 1 |
| Azure Communication Services Email (about $0.25 per 1,000) | 1 | 3 |
| Key Vault Standard (two secrets, few operations) | 1 | 1 |
| Application Insights / Log Analytics (5 GB/month free; daily cap) | 0 | 8 |
| Azure Monitor alert rules | 1 | 3 |
| Azure DNS zone (optional) | 1 | 2 |
| Google sign-in, managed identities, Defender free tier | 0 | 0 |
| **Total per month** | **about 115** | **about 158** |
| **Total per year** | **about 1,380** | **about 1,900** |

Mid-point: about **$137/month, $1,640/year**. With 10% GST: about $1,800/year (the high case with GST would exceed the grant). Headroom against the grant before GST: roughly 5% to 30%.

### Tier 2: With deployment slots (not recommended)

App Service S1 (Prod + staging slot + Dev slot on one plan) for blue/green and instant rollback.

| Item | Low | High |
|---|---:|---:|
| App Service S1 Linux plan | 80 | 90 |
| Front Door Standard + WAF custom rules | 38 | 48 |
| PostgreSQL Prod + Dev (as above) | 30 | 40 |
| Functions, storage and everything else (DNS, email, Key Vault, monitoring, alerts) | 6 | 22 |
| **Total per month** | **about 154** | **about 200** |
| **Total per year** | **about 1,850** | **about 2,400** |

Mid-point about $2,125/year: **at or over the grant**. Dev as a slot also shares resources with Prod.

### Tier 3: Full managed WAF (not affordable)

Front Door Premium (about $330/month base) adds managed OWASP rules, bot protection and Private Link. Total is roughly **$480 to $520/month (about $6,000/year)**, three times the grant.

### Cost effect of this revision

Dropping Entra External ID, Prisma and pg-boss saves nothing directly, because External ID was within its free tier and the libraries are free. Replacing pg-boss with Azure Functions adds roughly **$1 to 4 per month** (Functions plus the required storage account). Google sign-in is free.

Zone-redundant PostgreSQL high availability would roughly double database compute (about +$16 per month). It is not included and is not needed for this workload.

---

## 8. Cost levers

- **Host Dev as a second app on the Prod plan** (saves $13 to 16, but shares CPU and memory with Prod).
- **Prod on B1** if Node memory stays under about 1.5 GB (saves about $15).
- **Locally redundant backup on Prod** if WAM accepts a lower disaster-recovery level (small saving).
- **Drop Front Door** and use App Service managed certificates plus IP restrictions (saves about $40, but loses the WAF and rate limiting). Not recommended.
- **Run the reminder job inside the app** instead of Functions (saves $1 to 4 and one resource, but needs single-instance care so the job does not run twice).
- Reserved instances and savings plans are **not** covered by the grant.

---

## 9. Costs and conditions outside the grant

- Marketplace/third-party offers, reserved instances and support plans are excluded. Keep paid Defender plans off.
- Domain registration (about $15 to 30 AUD/year) is bought from a registrar.
- **Google Cloud project for the OAuth client:** free. Needs a WAM-owned Google account, an OAuth consent screen set to "External" and published to production. It requests only the `openid`, `email` and `profile` scopes, which do not need Google's sensitive-scope verification, but the branding and privacy-policy URL must be provided.
- Log Analytics ingestion over the free 5 GB costs about $4 to 5/GB; the daily cap limits this.
- Front Door egress is about $0.15 to 0.20/GB. File attachments, if added later, would raise this and need Blob storage with size limits.
- Credit does not roll over. When it runs out the subscription moves to pay-as-you-go. Set budget alerts **before** the first deployment.

---

## 10. Risks and open items

1. **No signature-based WAF** in affordable tiers. Mitigated at application level; document in the security review. Hand-written SQL makes the parameterised-query rule more important: enforce it in code review and lint.
2. **Gmail accounts are outside WAM's control** (no enforced MFA, no central disable besides the `app_user` flag). See Section 4.
3. **Google dependency:** if Google sign-in is unavailable, nobody can log in. There is no fallback login by design.
4. **Managed-identity database login:** the Entra token for PostgreSQL expires (about 1 hour). The `pg` pool must fetch a fresh token for each new connection (password callback). Test this early.
5. **Communication Services with managed identity:** confirm the exact role needed to send email with an Entra token before relying on it.
6. **Basic-tier App Service** has no slots or autoscale; a bad deploy means a short outage. Acceptable for a non-critical log tool.
7. **Burstable PostgreSQL (B-series)** can throttle under sustained load. Fine for this scale; resize to B2s (about +$25 per month) if needed.
8. **Price accuracy:** all figures are unverified estimates. Re-run in the Azure Pricing Calculator.

---

## 11. Answers to WAM's questions under this design

| # | Answer |
|---|---|
| Q1 Email for Azure access | Individual TCS corporate emails for each developer (no shared or personal accounts), MFA enforced on guest accounts. |
| Q2 Services | Front Door Standard, App Service, Functions, PostgreSQL Flexible Server, Key Vault, Application Insights/Log Analytics, Communication Services Email, VNet/Private DNS, Storage. No Container Apps, Container Registry or Entra External ID. End users sign in with Google. |
| Q3 Costs beyond grant | Estimated about $1,380 to 1,900/year (Tier 1), within the grant with modest headroom before GST. Exclusions listed in Section 9. |
| Q4 Contributor sufficiency | Mostly. Contributor cannot create role assignments (managed identity to Key Vault and Communication Services, CI identity). WAM either does these, or grants RBAC Administrator limited by conditions. The PostgreSQL Entra admin must also be set for each server. |
| Q5 Extra permissions | WAM registers resource providers: `Microsoft.Web`, `Microsoft.DBforPostgreSQL`, `Microsoft.Cdn`, `Microsoft.KeyVault`, `Microsoft.OperationalInsights`, `Microsoft.Insights`, `Microsoft.Communication`, `Microsoft.Storage`, `Microsoft.Network`. WAM (not TCS) owns the Google Cloud project and OAuth client and supplies the client ID and secret for Key Vault. No Entra External ID tenant or Microsoft Graph consent is needed. |
| Q6 Australian hosting | Yes for all WAM data: App Service, Functions, PostgreSQL and Key Vault in Australia East, backups to Australia Southeast, Communication Services data location set to Australia. Only the Google sign-in step happens with Google. |

---

## 12. Next steps

1. WAM chooses Tier 1 (recommended), accepts the custom-rules-only WAF and the Gmail sign-in limits.
2. Validate prices in the Azure Pricing Calculator.
3. WAM creates resource groups, registers providers, creates the Google Cloud OAuth client and sets budget alerts.
4. TCS builds the Terraform/OpenTofu modules and the Next.js app (Auth.js with Google, `pg` data module, SQL migrations, role middleware, managed-identity connection to PostgreSQL).
5. Build mentor onboarding (CSV to `app_user` plus invitation emails), the approval workflow with audit trail, and the reminder function.
6. Security review, load check on the B1ms database, go-live.
