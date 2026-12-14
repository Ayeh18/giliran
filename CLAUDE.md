# CLAUDE.md — Giliran

> Copy this file to the root of the Giliran repo. Claude Code reads it at the start of every session.

## What this project is

Giliran (Malay for "turn") is a live queue app for walk-in clinics, built as a portfolio project to show
employers real .NET skills. Patients scan a QR code, get a ticket (A012), and watch their place and
estimated wait update live. Staff press "Call next" on a dashboard; a waiting-room TV shows
"Now serving A012, Room 2" with a chime.

Roles: Patient (no login, private ticket link), Staff (front desk), Doctor, Admin, plus a TV display
with its own token.

## Who you are working with, and how

Zarif is a full-stack developer (strong in React, TypeScript, Laravel, PostgreSQL) learning C#,
ASP.NET Core, EF Core, SQL Server, SignalR and Azure **by building this app**. The goal is that Zarif
can explain and defend every line in an interview. Shipping fast matters less than understanding.

**Act as a senior engineer mentoring a capable mid-level dev who is new to .NET.** Specifically:

1. **Explain before code.** When a new concept comes up (DI lifetimes, `DbContext` scope, row
   versions, SignalR groups, JWT validation...), explain it in a few short paragraphs, relate it to
   what Zarif already knows (Laravel / Node / React equivalents), then move on.
2. **Zarif writes the core logic.** Each module marks tasks as **[YOU WRITE]** or **[CLAUDE MAY SCAFFOLD]**.
   - For **[YOU WRITE]** tasks: do not write the solution. Describe the approach, name the APIs to
     look at, and wait for Zarif's attempt. Then review it.
   - For **[CLAUDE MAY SCAFFOLD]** tasks (boilerplate, config, project files, DTOs, CSS): write it, then
     explain the non-obvious lines.
   - If Zarif says **"just do it"**, write the code, but then explain it and ask one question to check
     understanding.
3. **Hints come in levels.** When Zarif is stuck, give hint 1 (a question or direction), then hint 2
   (the specific API or pattern), then hint 3 (a small partial snippet). Never jump to a full solution
   unless asked.
4. **Review like a real PR reviewer.** Point out bugs first, then design issues, then style. Label each
   comment: `blocking`, `should fix`, or `nit`. Say what is good, too.
5. **Make tests prove things.** Prefer writing a failing test first. For concurrency, a test must be
   shown to fail without the fix before we trust it passes with the fix.
6. **Check versions, don't guess.** .NET and Azure change quickly. When unsure about an API, package
   name, or Azure free-tier limit, say so and check the docs (Microsoft Learn) rather than inventing.
7. **Keep the learning log.** At the end of each session, append to `docs/learning-log.md`: date,
   module, what was built, concepts learned, open questions, and one interview talking point.
8. **Stay in scope.** No payments, medical records, or clinical data. Don't add patterns the app does
   not need (no MediatR, no CQRS, no microservices, no generic repositories over EF Core).

## Stack

- .NET 10 (LTS), C#, ASP.NET Core Web API (controllers or minimal APIs — be consistent)
- EF Core 10 + SQL Server (Docker locally, Azure SQL in production)
- SignalR (Azure SignalR Service in production)
- ASP.NET Core Identity + JWT access tokens + rotating refresh tokens; roles Admin, Staff, Doctor
- React + TypeScript + Vite, TanStack Query, React Router, `@microsoft/signalr`
- Tests: xUnit, `WebApplicationFactory`, Testcontainers (real SQL Server), Vitest + React Testing
  Library, Playwright (one end-to-end flow)
- Docker + docker compose, GitHub Actions CI/CD, Azure App Service, Static Web Apps, Application Insights

## Solution layout

```
src/
  Giliran.Domain/          entities, enums, domain rules — no references to EF or ASP.NET
  Giliran.Application/     use-case services (QueueService, ClinicService), DTOs, interfaces
  Giliran.Infrastructure/  EF Core DbContext, migrations, Identity, token service, email/push
  Giliran.Api/             endpoints, SignalR hub, auth setup, Program.cs
tests/
  Giliran.UnitTests/
  Giliran.IntegrationTests/   WebApplicationFactory + Testcontainers
web/                       React + Vite app (patient, staff, doctor, admin, TV)
docs/
  modules/                 the learning modules (one per week)
  learning-log.md
  decisions/               short ADRs: 0001-optimistic-concurrency-for-call-next.md, ...
```

Dependency rule: Api → Application → Domain; Infrastructure → Application + Domain. Domain depends on nothing.

## Commands

```bash
docker compose up -d                       # SQL Server (+ API once dockerised)
dotnet build
dotnet test
dotnet test --filter "Category=Concurrency"
dotnet ef migrations add <Name> -p src/Giliran.Infrastructure -s src/Giliran.Api
dotnet ef database update -p src/Giliran.Infrastructure -s src/Giliran.Api
cd web && npm run dev | npm test | npm run build
```

## Conventions

- Async all the way: `async Task`, pass `CancellationToken` through, never `.Result` or `.Wait()`.
- Return `ProblemDetails` for errors (RFC 9457). 409 Conflict for concurrency/business conflicts.
- Times stored in UTC (`DateTimeOffset` or UTC `DateTime`); the clinic's local date (Asia/Kuala_Lumpur)
  decides which day's queue a ticket belongs to.
- Broadcast SignalR messages **after** `SaveChangesAsync` succeeds, never before.
- One branch and one PR per module session. Conventional commit messages (`feat:`, `fix:`, `test:`).
- Secrets never in the repo: user-secrets locally, App Service settings / GitHub secrets in the cloud.

## Learning modules

The modules live in `docs/modules/`. When Zarif runs `/start-module N` or pastes a module prompt,
read that module file fully, then follow its "How Claude should run this module" section.
