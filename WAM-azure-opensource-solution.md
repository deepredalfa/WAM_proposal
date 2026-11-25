# WAM Mentor Log App: Azure Solution with Open-Source Services

Prepared: 25 Nov 2026
Builds on: `WAM-requirement.txt` (container-first) and `WAM-azure-native-solution-and-cost.txt` (Azure PaaS with Azure SQL)
Funding: USD $2,000/year Microsoft Azure nonprofit grant (about $167/month, first-party Azure services only)

> **Price caveat.** All prices are approximate USD pay-as-you-go list prices for Australia East. They come from the author's knowledge of Azure pricing and were **not** checked against the live Azure Pricing Calculator. Treat them as ±15% and verify every line before committing. Australian invoices may add 10% GST; confirm whether the grant covers it.

---

## 1. Approach

Run **open-source technology on managed Azure platform services**. Azure operates the infrastructure (patching, backups, TLS, scaling), and WAM keeps standard open-source software at the core: PostgreSQL, Node.js/Next.js, OpenID Connect and OpenTelemetry. This keeps maintenance low, avoids proprietary data and auth lock-in, and leaves a clear exit path.

| Layer | Open-source technology | Azure service that runs or hosts it |
|---|---|---|
| Database | PostgreSQL | Azure Database for PostgreSQL Flexible Server |
| App framework | Next.js on Node.js | Azure App Service (Linux) |
| Data access | Prisma or Drizzle ORM | (in app code) |
| Background jobs | pg-boss (job queue on PostgreSQL) | (in app code, uses the same database) |
| Authentication | Auth.js (OIDC/OAuth 2.0) | Microsoft Entra External ID as the OIDC provider |
| Email | Nodemailer over standard SMTP | Azure Communication Services Email (SMTP endpoint) |
| Telemetry | OpenTelemetry | Application Insights / Log Analytics |
| Infrastructure as code | OpenTofu or Terraform | Azure Resource Manager |
| CI/CD | GitHub Actions | Azure via OIDC federation |

Design choices:

- **PostgreSQL stays the database.** It is managed (backups, patching, point-in-time restore) and portable (`pg_dump` / restore anywhere).
- **App Service instead of Container Apps.** There are no images, registry or WAF container to patch, and it costs less. If containers are wanted later, App Service can run the same Next.js Docker image unchanged.
- **Jobs inside the app with pg-boss.** Reminder emails and digests run as scheduled queue jobs stored in PostgreSQL. This removes a separate Functions app and storage account, and works safely with more than one instance.
- **Standard protocols at the edges.** Sign-in is OIDC and email is SMTP, so no Azure SDK is needed in app code.

---

## 2. Architecture

```
 Mentees / Mentors / Approvers / Admins
              |
              v
   Azure Front Door Standard  (TLS, custom domain, WAF custom rules)
              |   only AzureFrontDoor.Backend + X-Azure-FDID allowed
              v
   Azure App Service (Linux, Node 20)  <--- Key Vault references (secrets)
   Next.js web + API, Auth.js, pg-boss workers
       |            |             |               \
       |  OIDC      |  SMTP       | OpenTelemetry   \  VNet integration
       v            v             v                  v
 Entra External   ACS Email   App Insights /    Azure Database for PostgreSQL
 ID (sign-in)    (reminders)  Log Analytics     Flexible Server (private access,
                                                Entra auth, geo-redundant backup)
```

Region: **Australia East (Sydney)**. Database backups are geo-redundant to Australia Southeast (Melbourne). The External ID tenant location is set to Australia so user data stays onshore.

Environments: **Dev** and **Prod** as separate App Service apps and separate PostgreSQL servers, in separate resource groups, one subscription. Prod deployments need manual approval.

---

## 3. Components and their purpose

| # | Component | Open source? | Purpose in this solution |
|---|---|---|---|
| 1 | **Azure Front Door Standard** | No (Azure service) | Public entry point. Terminates TLS with a free managed certificate on WAM's custom domain, absorbs network-level attacks at the edge, and hosts the WAF policy (rate limiting, Australia-only geo-filter, IP rules). Hides the App Service from direct internet access. |
| 2 | **Azure App Service (Linux, Node 20)** | Runs open-source Node.js | Hosts the Next.js app: the responsive UI and the REST/API for logs, approvals and admin. Provides the managed OS, runtime patching, health checks and (on higher tiers) deployment slots. |
| 3 | **Next.js (standalone build)** | Yes (MIT) | The responsive web UI and API in one codebase. Server-side rendering keeps tokens and business rules on the server. |
| 4 | **Azure Database for PostgreSQL Flexible Server** | Yes (PostgreSQL) | System of record: users, mentor/mentee assignments, log entries, approval states and the audit trail. Managed backups (7 to 35 days), point-in-time restore, automatic patching, and private network access only. |
| 5 | **Prisma or Drizzle ORM** | Yes | Type-safe data access and schema migrations. Avoids vendor-specific SQL so the database can be moved. |
| 6 | **pg-boss** | Yes (MIT) | Reliable job queue and scheduler using PostgreSQL. Sends reminder emails, overdue-log digests and "log awaiting approval" notifications, with retries. |
| 7 | **Microsoft Entra External ID** | No (Azure service, standard OIDC) | Identity provider for mentors, mentees, approvers and admins: sign-in, invitations, MFA and password reset. Issues OIDC tokens carrying the user's **app role**. Free for the first 50,000 monthly active users (confirm current terms). |
| 8 | **Auth.js** | Yes (ISC) | OIDC client library in the app. Handles sessions and role claims without Azure-specific code, so the identity provider can be swapped later (for example, Keycloak). |
| 9 | **Azure Communication Services Email** | No (Azure service, standard SMTP) | Sends invitation, reminder and approval emails from a WAM domain with SPF/DKIM. Called through plain SMTP using Nodemailer. |
| 10 | **Azure Key Vault** | No | Holds secrets (auth client secret, SMTP credentials, session keys). App Service reads them through managed identity and Key Vault references, so no secrets sit in code, images or pipelines. |
| 11 | **Managed identities** | No | Passwordless access: App Service to Key Vault, and (preferred) App Service to PostgreSQL through Entra authentication, so there is no stored database password. |
| 12 | **Virtual Network + delegated subnets + Private DNS zone** | No | Keeps PostgreSQL off the public internet. App Service reaches it through regional VNet integration. |
| 13 | **Application Insights + Log Analytics** | Uses OpenTelemetry (open source) | Collects traces, logs and metrics from the app via OpenTelemetry. Powers dashboards and alerts. A daily ingestion cap (about 0.5 GB) prevents surprise bills. |
| 14 | **Azure Monitor alerts + Cost Management budgets** | No | Alerts on 5xx rate, response time, database CPU/storage and failed jobs. Budget alerts at 50/80/100% protect the grant so WAM's card is never charged unexpectedly. |
| 15 | **GitHub Actions (OIDC to Azure)** | Platform is not open source; workflows are portable | Builds, tests, scans and deploys with no stored Azure secrets. Runs database migrations and gates Prod behind manual approval. |
| 16 | **OpenTofu / Terraform** | Yes (OpenTofu is MPL; Terraform uses the BSL licence) | Provisions all infrastructure repeatably so Dev and Prod match and can be rebuilt. |
| 17 | **Dependabot + CodeQL** | CodeQL is free for public repos or with GitHub code security | Dependency and static code scanning in CI. Replaces image scanning because there are no custom images. |
| 18 | **Azure DNS (optional)** | No | Hosts WAM's DNS zone for the custom domain and email records, if WAM does not already manage DNS elsewhere. |
| 19 | **Microsoft Defender for Cloud (free tier)** | No | Free security posture recommendations. Paid plans stay off. |

---

## 4. Users, roles and approval workflow

Roles are defined as **Entra app roles**, arrive in the OIDC token, and are enforced by app middleware.

| Role | Can do |
|---|---|
| **Mentor** | Create and edit own log entries, submit them for approval |
| **Approver** (separate role, as WAM requires) | Review, approve or reject (with comment) the logs of assigned mentors; cannot approve own entries |
| **Admin** (WAM staff) | Manage users, assignments, reports, system settings |

Workflow: `Draft -> Submitted -> Approved | Rejected (with comment) -> Resubmitted`. Every transition is written to an append-only audit table (who, when, from state, to state).

**Onboarding mentors:**

1. Admin uploads a CSV of mentors on an admin page.
2. The app calls Microsoft Graph to send External ID invitations and assign the app role (needs the `User.Invite.All` Graph permission, admin-consented by WAM).
3. The sign-up flow is limited to invited emails, with email one-time-passcode MFA (SMS MFA is a paid add-on, so avoid it).
4. First login shows a short guide, and the app sends a welcome email.

---

## 5. Security

- **Edge:** Front Door Standard WAF **custom rules only**: rate limiting, geo-filter (Australia), IP rules.
  - Standard has **no Microsoft-managed OWASP rule set**. Front Door Premium (about $330/month base) does, but it is far over budget.
  - Bot protection is also, as far as the author knows, Premium-only. Verify, because `WAM-requirement.txt` lists it under Standard.
- **Bypass protection:** App Service access restrictions allow only the `AzureFrontDoor.Backend` service tag plus a matching `X-Azure-FDID` header. The SCM/Kudu site is restricted or disabled.
- **Application-level mitigations** (they stand in for signature-based WAF rules): parameterised queries via the ORM only, React output encoding, strict Content-Security-Policy, schema validation of all input (for example zod), secure cookies, and CSRF protection.
- **Database:** private access only (public access disabled), TLS enforced, Entra authentication via managed identity, application role limited to its own schema, no DDL rights at runtime. Migrations run under a separate CI identity.
- **Secrets:** Key Vault in RBAC mode with soft delete and purge protection.
- **Transport and platform:** HTTPS only, TLS 1.2+, FTP disabled.
- **Supply chain:** Dependabot and CodeQL in CI.

### RBAC

| Who | Role | Scope |
|---|---|---|
| WAM admins | Owner | Subscription |
| TCS developers (guests, MFA enforced) | Contributor | Resource group |
| TCS lead | RBAC Administrator, limited by conditions to Key Vault Secrets User and Website Contributor | Resource group |
| GitHub Actions (OIDC) | Website Contributor | Resource group |
| App managed identity | Key Vault Secrets User; PostgreSQL role for the app | Key Vault, database |
| Support / auditors | Reader, Cost Management Reader | Resource group |

---

## 6. CI/CD

1. OpenTofu/Terraform provisions the infrastructure (plan on pull request, manual apply approval for Prod).
2. GitHub Actions logs in with OIDC, builds the Next.js standalone bundle, runs tests, Dependabot and CodeQL.
3. Deploys to Dev, then waits for approval before Prod.
4. Runs database migrations as a pipeline step before the new version starts.
5. Health-checks `/api/health`. On the lean tier a failed check triggers a redeploy of the last good version. With deployment slots (higher tier) it swaps back instantly.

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
| Private DNS zone | 1 | 1 |
| Azure Communication Services Email (about $0.25 per 1,000) | 1 | 3 |
| Key Vault Standard | 1 | 1 |
| Application Insights / Log Analytics (5 GB/month free; daily cap) | 0 | 8 |
| Azure Monitor alert rules | 1 | 3 |
| Azure DNS zone (optional) | 1 | 2 |
| Entra External ID (first 50,000 MAU free), Defender free tier | 0 | 0 |
| **Total per month** | **about 114** | **about 154** |
| **Total per year** | **about 1,370** | **about 1,850** |

Mid-point: about **$134/month, $1,610/year**. With 10% GST: about $1,770/year. Headroom against the grant: roughly 7% to 30%.

### Tier 2: With deployment slots (not recommended)

App Service S1 (Prod + staging slot + Dev slot on one plan) for blue/green and instant rollback.

| Item | Low | High |
|---|---:|---:|
| App Service S1 Linux plan | 80 | 90 |
| Front Door Standard + WAF custom rules | 38 | 48 |
| PostgreSQL Prod + Dev (as above) | 30 | 40 |
| Everything else (DNS, email, Key Vault, monitoring, alerts) | 5 | 18 |
| **Total per month** | **about 153** | **about 196** |
| **Total per year** | **about 1,840** | **about 2,350** |

Mid-point about $2,100/year: **at or over the grant**. Dev as a slot also shares resources with Prod.

### Tier 3: Full managed WAF (not affordable)

Front Door Premium (about $330/month base) adds managed OWASP rules, bot protection and Private Link. Total is roughly **$480 to $520/month (about $6,000/year)**, three times the grant.

### Cost effects of using PostgreSQL instead of Azure SQL

| | Azure SQL (previous doc) | PostgreSQL Flexible (this doc) |
|---|---|---|
| Prod database | S0: about $15 to 20 | B1ms + 32 GB + GRS backup: about $22 to 28 |
| Dev database | Basic: about $5 | B1ms, stopped off-hours: about $8 to 12 |
| Private access | Private endpoint about $8, or free service endpoint | Free (VNet delegated subnet) plus Private DNS about $1 |
| Net effect | | About +$10 to 15 per month, offset by dropping Functions and storage (about $1 to 4) |

Zone-redundant high availability would roughly double PostgreSQL compute (about +$16 per month). It is not included and is not needed for this workload.

---

## 8. Cost levers

- **Host Dev as a second app on the Prod plan** (saves $13 to 16, but shares CPU and memory with Prod).
- **Prod on B1** if Node memory stays under about 1.5 GB (saves about $15).
- **Skip geo-redundant backup** on Dev (already assumed) and consider locally redundant on Prod if WAM accepts the lower disaster-recovery level.
- **Drop Front Door** and use App Service managed certificates plus IP restrictions (saves about $40, but loses the WAF and rate limiting). Not recommended.
- Reserved instances and savings plans are **not** covered by the grant.

---

## 9. Costs and conditions outside the grant

- Marketplace/third-party offers, reserved instances and support plans are excluded. Keep paid Defender plans off.
- Domain registration (about $15 to 30 AUD/year) is bought from a registrar.
- SMS MFA in External ID is charged per message. Avoid it.
- Log Analytics ingestion over the free 5 GB costs about $4 to 5/GB; the daily cap limits this.
- Front Door egress is about $0.15 to 0.20/GB. File attachments, if added later, would raise this and need Blob storage with size limits.
- Credit does not roll over. When it runs out the subscription moves to pay-as-you-go. Set budget alerts **before** the first deployment.

---

## 10. Risks and open items

1. **No signature-based WAF** in affordable tiers. Mitigated at application level; document in the security review.
2. **Entra External ID** is a newer product. Confirm app roles, invite-only sign-up and Graph invitations work in WAM's tenant before building onboarding.
3. **Basic tier App Service** has no slots or autoscale; a bad deploy means a short outage. Acceptable for a non-critical log tool.
4. **pg-boss** puts light job-polling load on a small (B1ms burstable) database. Monitor CPU credits; resize to B2s if needed (about +$25 per month).
5. **Burstable PostgreSQL (B-series)** can throttle under sustained load. Fine for this scale.
6. **Price accuracy:** all figures are unverified estimates. Re-run in the Azure Pricing Calculator.

---

## 11. Updates to WAM's questions

| # | Answer under this design |
|---|---|
| Q2 Services | Front Door Standard, App Service, PostgreSQL Flexible Server, Key Vault, Application Insights/Log Analytics, Communication Services Email, Entra External ID, VNet/Private DNS. No Container Apps or Container Registry. |
| Q3 Costs beyond grant | Estimated about $1,370 to 1,850/year (Tier 1), within the grant with modest headroom. Exclusions listed in Section 9. |
| Q4 Contributor sufficiency | Mostly. Contributor cannot create role assignments (managed identity to Key Vault and PostgreSQL, CI identity). WAM either does these, or grants RBAC Administrator limited by conditions. |
| Q5 Extra permissions | WAM registers resource providers: `Microsoft.Web`, `Microsoft.DBforPostgreSQL`, `Microsoft.Cdn`, `Microsoft.KeyVault`, `Microsoft.OperationalInsights`, `Microsoft.Insights`, `Microsoft.Communication`, `Microsoft.Network`. WAM creates the External ID tenant and app registrations, and consents to the Graph `User.Invite.All` permission. |
| Q6 Australian hosting | Yes. All resources in Australia East, geo-backups to Australia Southeast, External ID tenant in Australia, Communication Services data location set to Australia. |

---

## 12. Next steps

1. WAM chooses Tier 1 (recommended) and accepts the custom-rules-only WAF.
2. Validate prices in the Azure Pricing Calculator.
3. WAM creates resource groups, registers providers, creates the External ID tenant and sets budget alerts.
4. TCS builds the Terraform/OpenTofu modules and the Next.js app (Auth.js, ORM, pg-boss, role middleware).
5. Build mentor bulk onboarding, the approval workflow with audit trail, and reminder jobs.
6. Security review, load check on the B1ms database, go-live.
