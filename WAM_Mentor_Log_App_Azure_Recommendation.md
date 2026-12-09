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
| Schema migrations | `node-pg-migrate` (plain SQL migration files) | Run from the CI pipeline |
| Background jobs | Azure Functions runtime (open source), timer trigger | Azure Functions (Flex Consumption plan, VNet-integrated) |
| Authentication | Auth.js with the Google provider (OpenID Connect) | Google sign-in; no Azure identity service for end users |
| Email | Azure Communication Services Email API | Azure Communication Services Email |
| Telemetry | OpenTelemetry | Application Insights / Log Analytics |
| Infrastructure as code | OpenTofu or Terraform | Azure Resource Manager |
| CI/CD | GitHub Actions | Azure via OIDC federation |

Design choices:

- **PostgreSQL stays the database.** Managed backups, patching and point-in-time restore, and portable (`pg_dump` / restore anywhere).
- **No ORM.** The app uses `pg` with parameterised queries (`$1, $2, ...`) kept in one small data-access module. Migrations are versioned `.sql` files. This means less abstraction and fewer dependencies. The trade-off is that developers write and review SQL by hand, and type safety is up to the team (for example a thin typed wrapper or zod validation on results).
- **App Service instead of Container Apps.** No images, registry or WAF container to patch, and it costs less. App Service can still run a Docker image later.
- **Scheduled jobs in Azure Functions.** One timer-triggered function sends reminder emails, overdue-log digests and "awaiting approval" notices. It uses its own managed identity with limited database rights. It runs on the **Flex Consumption** plan because the classic Consumption plan has no VNet integration and so cannot reach the private PostgreSQL server. Microsoft is also retiring the Linux Consumption plan in September 2028.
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
   Azure App Service (Linux, Node 24)          Azure Functions (Flex, timer)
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

Environments: **Dev** and **Prod** as separate apps and separate PostgreSQL servers, in separate resource groups, one subscription. Each environment has its own managed identities and its own Google OAuth client. Prod deployments need manual approval. Dev is not behind Front Door, so its App Service allows only TCS and WAM IP ranges. Each environment has its own VNet, linked to the PostgreSQL private DNS zone. App Service and Functions reach the database through regional VNet integration.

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

## 4. Security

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
  - Bot protection is also Premium-only. WAM's requirements list it under Standard, so confirm this in the Azure Pricing Calculator before sign-off.
  - WAF custom rules are included in the Front Door Standard base fee.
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

## 5. CI/CD

1. OpenTofu/Terraform provisions the infrastructure (plan on pull request, manual apply approval for Prod).
2. GitHub Actions logs in with OIDC, builds the Next.js standalone bundle, runs tests, Dependabot and CodeQL.
3. Deploys to Dev, then waits for approval before Prod.
4. Runs `node-pg-migrate` as a pipeline step under the migration identity before the new version starts. Migrations must be backward compatible so a rollback is safe.
5. Deploys the Functions app.
6. Health-checks `/api/health`. On the Basic tier recommended here (no deployment slots), a failed check triggers a redeploy of the last good version. With deployment slots (Standard tier or above) it swaps back instantly.

---

## 6. Monthly cost estimate (USD, Australia East, approximate)

**Assumptions:** about 100 to 300 active users; up to a few hundred log entries a day; fewer than 20 GB web egress a month; fewer than 5,000 emails a month; database under 5 GB; 24x7 Prod; Dev PostgreSQL stopped outside working hours; no reserved instances (the grant does not cover them).

### Recommended Azure Services

Prod on App Service B2, Dev on B1, no deployment slots.

| Item | Cost Projection (Low) per month in USD | Cost Projection (High) per month in USD |
|---|---:|---:|
| App Service plan B2 Linux (2 vCPU, 3.5 GB): Prod | 28 | 32 |
| App Service plan B1 Linux: Dev | 13 | 16 |
| Front Door Standard (base about $35 plus requests/egress), WAF custom rules | 38 | 48 |
| PostgreSQL Flexible Server B1ms, 32 GB, geo-redundant backup: Prod | 22 | 28 |
| PostgreSQL Flexible Server B1ms, 32 GB: Dev (stopped off-hours by a scheduled job; storage still billed) | 8 | 12 |
| Azure Functions Flex Consumption (timer jobs; free monthly grant) | 0 | 1 |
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

Mid-point: about **$137/month, $1,640/year**. With 10% GST: about $1,800/year. Headroom against the grant before GST: roughly 5% to 30%.

**Grant:** this estimate assumes an Azure grant of **$2,000 a year**. With GST, the high case comes to about $2,090, which is **over the grant**. Confirm the grant amount with WAM, and whether GST is paid from it.

**Price check:** these figures were checked against Azure public retail prices (pay-as-you-go, Australia East) in December 2026:

- App Service: B1 about $13.90/month, B2 about $27/month.
- PostgreSQL: B1ms about $19/month, plus $0.138/GB-month storage.
- Front Door Standard: $35 base, plus about $0.11/GB to users.

---

## 7. Cost levers

- **Host Dev as a second app on the Prod plan** (saves $13 to 16, but shares CPU and memory with Prod).
- **Prod on B1** if Node memory stays under about 1.5 GB (saves about $15).
- **Locally redundant backup on Prod** if WAM accepts a lower disaster-recovery level (small saving).
- **Drop Front Door** and use App Service managed certificates plus IP restrictions (saves about $40, but loses the WAF and rate limiting). Not recommended.
- **Run the reminder job inside the app** instead of Functions (saves $1 to 4 and one resource, but needs single-instance care so the job does not run twice). Another option is to host the function app on the existing Prod App Service plan, which already has VNet integration and adds no cost.
- **Automate the Dev PostgreSQL stop/start schedule** (for example a GitHub Actions cron job or an Azure Automation runbook). A stopped Flexible Server starts itself again after 7 days. Without the schedule, Dev PostgreSQL costs about $23/month instead of $8 to 12.
- Reserved instances and savings plans are **not** covered by the grant.

---

## 8. Costs and conditions outside the grant

- Marketplace/third-party offers, reserved instances and support plans are excluded. Keep paid Defender plans off.
- **Google Cloud project for the OAuth client:** free. Needs a WAM-owned Google account, an OAuth consent screen set to "External" and published to production. It requests only the `openid`, `email` and `profile` scopes, which do not need Google's sensitive-scope verification, but the branding and privacy-policy URL must be provided.
- Log Analytics ingestion beyond the free 5 GB a month costs about $3.34/GB in Australia East. The daily cap limits this.
- Front Door Standard (Australia zone) charges about $0.11/GB for data sent to users, plus about $0.08/GB from the origin to Front Door. File attachments, if added later, would raise this and need Blob storage with size limits.
- Credit does not roll over. When it runs out the subscription moves to pay-as-you-go. Set budget alerts **before** the first deployment.

---

## 9. Risks and open items

1. **No signature-based WAF:**  Mitigated at application level; document in the security review. Hand-written SQL makes the parameterised-query rule more important: enforce it in code review and lint.
2. **Gmail accounts are outside WAM's control** (no enforced MFA, no central disable besides the `app_user` flag). See Section 4.
3. **Google dependency:** if Google sign-in is unavailable, nobody can log in. There is no fallback login by design.
4. **Managed-identity database login:** the Entra token for PostgreSQL expires (about 1 hour). The `pg` pool must fetch a fresh token for each new connection (password callback). Test this early.
5. **Communication Services with managed identity:** confirm the exact role needed to send email with an Entra token before relying on it.
6. **Basic-tier App Service** has no slots or autoscale; a bad deploy means a short outage. Acceptable for a non-critical log tool.
7. **Burstable PostgreSQL (B-series)** can throttle under sustained load. This is fine for this scale. If it becomes a problem, B2s costs about $76/month, roughly **$57/month more** than B1ms, which would push the annual total past the grant. Tune queries and indexes first.
8. **Dev environment exposure and cost:** Dev is not behind Front Door, so keep its IP restrictions current. If the Dev PostgreSQL stop/start schedule fails, the server runs 24x7 (about +$13/month).
9. **Functions networking:** the reminder job needs Flex Consumption (or a dedicated plan) with VNet integration to reach the private database. The classic Consumption plan would not connect.
10. **Price accuracy:** figures were checked against Azure public retail prices in December 2026 and are still estimates. Re-run them in the Azure Pricing Calculator before sign-off.

---

## 10. Answers to WAM's questions under this design

| # | Answer |
|---|---|
| Q1 Email for Azure access | Individual TCS corporate emails for each developer (no shared or personal accounts), MFA enforced on guest accounts. |
| Q2 Services | Front Door Standard, App Service, Functions (Flex Consumption), PostgreSQL Flexible Server, Key Vault, Application Insights/Log Analytics, Communication Services Email, VNet/Private DNS, Storage. No Container Apps, Container Registry or Entra External ID. End users sign in with Google. |
| Q3 Costs beyond grant | Estimated about $1,380 to 1,900/year before GST, within a $2,000/year grant. The high case with GST (about $2,090) would exceed it. Exclusions are listed in Section 8. |
| Q4 Contributor sufficiency | Mostly. Contributor cannot create role assignments (managed identity to Key Vault and Communication Services, CI identity). WAM either does these, or grants RBAC Administrator limited by conditions. The PostgreSQL Entra admin must also be set for each server. |
| Q5 Extra permissions | WAM registers resource providers: `Microsoft.Web`, `Microsoft.DBforPostgreSQL`, `Microsoft.Cdn`, `Microsoft.KeyVault`, `Microsoft.OperationalInsights`, `Microsoft.Insights`, `Microsoft.Communication`, `Microsoft.Storage`, `Microsoft.Network`. WAM (not TCS) owns the Google Cloud project and OAuth client and supplies the client ID and secret for Key Vault. No Entra External ID tenant or Microsoft Graph consent is needed. |
| Q6 Australian hosting | Yes for all WAM data: App Service, Functions, PostgreSQL and Key Vault in Australia East, backups to Australia Southeast, Communication Services data location set to Australia. Only the Google sign-in step happens with Google. |

---
