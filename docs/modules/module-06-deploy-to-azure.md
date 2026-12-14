# Module 6 — Deploy to Azure (go live)

**Week 6 · about 8 hours**
**Done when:** the live link works on your phone, and merging to `main` deploys automatically.

> Never cut this week. If earlier weeks slipped, deploy what you have. A smaller app that's live beats a
> bigger one on your laptop, and from this week the link goes on your resume.

## Why employers care

Azure, CI/CD and "can you get it to production" are on most local .NET ads. Deploying with GitHub
Actions using OIDC (no stored passwords), running migrations safely, configuring secrets properly, and
watching logs in Application Insights are exactly what you'll do in the job.

## Learning goals

- Create and connect the Azure resources: resource group, Azure SQL (free offer), App Service (Free F1),
  Static Web Apps (Free), Azure SignalR Service (Free), Application Insights.
- Configure the API for production: settings, connection strings, CORS, forwarded headers, retries.
- Deploy from GitHub Actions with OpenID Connect federated credentials instead of secrets where possible.
- Apply EF Core migrations as a pipeline step, not at app startup.
- Read logs, traces and failures in Application Insights.
- Stay inside the free tiers and set a budget alert.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Resource groups, regions | Put everything in one group in Southeast Asia (Singapore), if the free offers are available there | "Azure regions" |
| Azure SQL free offer | Monthly vCore-seconds and storage; choose "auto-pause until next month" so it can't bill you; resumes slowly after idle pauses | "Azure SQL Database free offer" |
| App Service plans | F1: limited CPU minutes per day, no Always On, so the app sleeps when idle | "App Service plans", "App Service limits" |
| Azure SignalR Service | Clients connect to the service, not your server; free tier has connection and message limits | "Azure SignalR Service quotas", "AddAzureSignalR" |
| Static Web Apps | Hosts the built React app; SPA fallback via `staticwebapp.config.json` | "staticwebapp.config.json navigationFallback" |
| OIDC in GitHub Actions | `azure/login` with a federated credential; no long-lived secret | "Use GitHub Actions to connect to Azure OpenID Connect" |
| Migration bundles / idempotent scripts | Apply schema changes as a deliberate step | "EF Core applying migrations", "migration bundles" |
| Application Insights | Requests, dependencies, exceptions, logs; OpenTelemetry-based Azure Monitor distro | "Azure Monitor OpenTelemetry ASP.NET Core" |

## Paste into Claude Code

```text
We're starting Giliran Module 6 (week 6): deploy to Azure. Read CLAUDE.md and docs/modules/module-06-deploy-to-azure.md.

Be my mentor and my careful ops buddy:
- Before we create anything, check current Azure free-tier limits and availability on Microsoft's pages (Azure SQL free offer, App Service F1, SignalR Free, Static Web Apps Free, Application Insights) and tell me what you found and where, rather than trusting memory. Flag anything that could cost money.
- Walk me through creating resources with the Azure CLI (I'll run the commands myself; explain each one first). Help me write them into scripts/azure-setup.sh so it's repeatable.
- I write: production configuration (settings, CORS, forwarded headers, SQL retry), the decision on how migrations run, and the demo seeder. You may scaffold the GitHub Actions deploy workflow, then I explain each step back.
- Use OIDC federated credentials for GitHub -> Azure, not publish profiles or client secrets, unless it's blocked; explain the trade-off.
- Finish with a production smoke test on my phone and a check in Application Insights.
```

## How Claude should run this module

- Session A: tasks 1–3 (resources + API config). Session B: tasks 4–6 (migrations, deploy API, deploy web).
  Session C: tasks 7–9 (SignalR service, monitoring, demo data, smoke test).
- Zarif runs every Azure command. Never paste secrets into chat or commit them.
- Check limits and prices on Microsoft's pages; they change.

## Tasks

### 1. Create resources [YOU RUN, Claude explains]

With the Azure CLI, in one resource group:
- Azure SQL logical server + database using the **free offer**, with "auto-pause until next month".
- App Service plan **F1** (Linux) + Web App with the .NET 10 runtime (check F1 supports it in your region).
- Static Web App (Free).
- Azure SignalR Service (Free), service mode **Default**.
- Application Insights (workspace-based).
- A **budget** with an alert at a tiny amount, so you hear about any charge immediately.

Save the commands in `scripts/azure-setup.sh` (no secrets in it).

### 2. Production configuration [YOU WRITE]

- All settings via configuration keys; production values in App Service settings (connection strings,
  JWT signing key, SignalR connection string, App Insights connection string). Nothing in `appsettings.Production.json` that's secret.
- **CORS:** allow exactly the Static Web App origin (and your custom domain later), with credentials.
- **Forwarded headers:** App Service sits behind a proxy, so the app sees the proxy's IP and scheme.
  Enable forwarded headers (needed for HTTPS redirects and Module 9's rate limiting).
- **SQL retries:** `EnableRetryOnFailure` on the SQL Server provider. Azure SQL free offer pauses when idle
  and the first connection fails or is slow while it resumes. Ask Claude: does this interact with your
  Module 3 retry loop or any explicit transactions?
- Health endpoint stays anonymous and cheap.

### 3. Token storage across domains [YOU DECIDE, update ADR 0001]

Static Web Apps (`*.azurestaticapps.net`) and App Service (`*.azurewebsites.net`) are different sites. If
your refresh token is in a cookie, it's a cross-site cookie: it needs `SameSite=None; Secure`, and some
browsers (Safari) block third-party cookies. Options to discuss with Claude:
- A custom domain for both (`app.` and `api.` of one domain) so cookies are same-site.
- Proxying API calls through Static Web Apps' linked backend (check which plan it needs).
- Keeping the refresh token out of cookies, with the XSS trade-off.
Pick one, test it on your phone in Safari *and* Chrome, and record it.

### 4. Migrations as a pipeline step [YOU WRITE the decision, CLAUDE MAY SCAFFOLD the step]

Don't call `Database.Migrate()` at startup in production. Ask Claude why (several instances racing to
migrate, startup failures, permissions). Instead:
- Generate an **idempotent SQL script** (`dotnet ef migrations script --idempotent`) or a **migration
  bundle** in CI, and apply it in the deploy job before the app is updated.
- The runner needs network access to Azure SQL; check how your chosen action handles the SQL firewall.
- Make sure the app's own SQL login (or managed identity) has only the rights it needs at runtime.

### 5. Deploy the API from GitHub Actions [CLAUDE MAY SCAFFOLD, you explain every step]

- `deploy.yml`: on push to `main`, after the CI jobs pass. Uses a GitHub **environment** called `production`.
- `azure/login` with OIDC (federated credential on an app registration or user-assigned identity, scoped
  to the resource group).
- `dotnet publish -c Release`, apply migrations, deploy with `azure/webapps-deploy`.
- Smoke test: call `/health` and fail the job if it isn't healthy.

### 6. Deploy the React app [CLAUDE MAY SCAFFOLD]

- Static Web Apps deploy action; `VITE_API_URL` set at build time to the API's URL.
- `staticwebapp.config.json` with `navigationFallback` so `/t/...` and `/tv/...` deep links work on reload.
- Check: open a ticket link directly on your phone; it must load, not 404.

### 7. Azure SignalR Service [YOU WRITE the wiring]

- Add the Azure SignalR SDK and `.AddAzureSignalR()` when its connection string is configured; plain
  SignalR locally and in tests.
- Understand the flow: the client calls `/hubs/queue/negotiate` on your API, then connects to the Azure
  service; your server keeps a connection to the service. Your hub code doesn't change.
- Watch the free tier's concurrent-connection limit in your demo (each open tab counts).

### 8. Application Insights [YOU WRITE]

- Add the Azure Monitor OpenTelemetry distro and configure it from the connection string.
- Structured logging (`logger.LogInformation("Called {TicketCode} to {RoomId}", ...)`), not string concatenation.
- Log a concurrency retry at Information and an exhausted retry at Warning, so you can query them later.
- In the portal: find one request, its SQL dependency calls, and a deliberately triggered exception.
- Keep sampling and log levels sensible so you stay inside the free data allowance.

### 9. Demo clinic and smoke test [YOU WRITE the seeder]

- An idempotent seeder (runs safely twice) for "Klinik Demo Giliran": 2 rooms, 1 doctor, demo accounts for
  admin/staff/doctor with passwords from configuration, a TV display link.
- Print the QR for the join page and scan it with your phone.
- Run a mini walk-in day on the live site: phone as patient, laptop as staff, another tab as TV.
- Note the cold-start time after the app has been idle. It goes in the README.

## Acceptance checks

- [ ] Live link works on your phone (join by QR, see your ticket update when you call next from the laptop).
- [ ] Merging a PR to `main` deploys both API and web automatically; the deploy job runs a health check.
- [ ] No secrets in the repo or workflow files; GitHub → Azure uses OIDC.
- [ ] Migrations run in the pipeline, not at startup.
- [ ] Application Insights shows requests, SQL dependencies, and your custom logs.
- [ ] Budget alert set. Free-tier settings confirmed (SQL auto-pause until next month).
- [ ] Demo logins work. Resume updated with the live link.

## Senior engineer gotchas

- **Cold starts are real** on F1 and the free SQL offer. Say so in the README; don't hide it.
- **F1 has no Always On**: background timers stop when the app sleeps. This matters in Module 7.
- **Don't log secrets or full tokens.** Check your logs for the hub's `access_token` query string.
- **Deep links 404 on static hosts** without SPA fallback.
- **CORS errors hide real errors.** A 500 without CORS headers shows up as a CORS error in the browser. Check the server logs first.
- **One region.** Put everything in the same region to avoid latency between the API, SQL and SignalR.

## Interview talking points

- "Every merge to main runs the tests, applies EF Core migrations as an idempotent script, deploys the API
  to App Service and the React app to Static Web Apps, then health-checks the deploy. GitHub signs in to
  Azure with OIDC, so there are no stored Azure passwords."
- "I used Azure SignalR Service so real-time connections don't sit on the web server, which also makes
  scaling out possible without a backplane."
- "I run it entirely on free tiers and documented the trade-offs: cold starts and connection limits."

## Self-quiz

1. Why not run migrations at app startup in production?
2. What does OIDC replace in the GitHub → Azure login, and why is it better?
3. A ticket link works when clicked inside the app but 404s on refresh. Why, and the fix?
4. How does a client end up connected to Azure SignalR Service instead of your API?
5. What happens to a `BackgroundService` timer on an F1 App Service at 3 AM?
6. Your browser shows a CORS error on call-next in production. What do you check first?

<details><summary>Answers</summary>

1. Several instances could race, a failed migration takes the app down at startup, and the runtime login
   would need schema-change rights. A pipeline step is deliberate, visible and can be stopped.
2. Long-lived secrets (publish profiles, client secrets). GitHub gets a short-lived token from Azure based
   on a trust relationship scoped to the repo/branch/environment; nothing to leak or rotate.
3. The static host has no file at that path. Configure SPA navigation fallback to `index.html`.
4. It calls `negotiate` on your API, which returns the service URL and an access token; the client then connects to the service.
5. If the app has gone idle and been unloaded (no Always On), the timer isn't running at all.
6. The server logs / Application Insights: often it's a 500 or a 401 that didn't include CORS headers. Then the allowed origins.

</details>
