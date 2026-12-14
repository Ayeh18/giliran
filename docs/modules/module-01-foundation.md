# Module 1 — Foundation: solution, Docker, EF Core, CI

**Week 1 · about 8 hours**
**Done when:** `docker compose up` runs the API and the database, the first migration has been applied,
and CI is green on GitHub.

## Why employers care

Every .NET team has a layered solution, EF Core migrations, a local SQL Server in Docker, and a
pipeline that builds and tests on every PR. Being able to set that up from an empty folder, and explain
why each project exists, is the baseline for a junior-to-mid .NET role.

## Learning goals

By the end of this week you can:

- Create a multi-project .NET solution and explain the dependency direction between projects.
- Explain dependency injection in ASP.NET Core and the three lifetimes (singleton, scoped, transient).
- Model entities in EF Core, configure them with the Fluent API, and create and apply migrations.
- Run SQL Server in Docker and connect to it with a connection string from user-secrets.
- Read and explain a GitHub Actions workflow that restores, builds, and tests.

## Concepts to understand first

| Concept | What to know | Search Microsoft Learn for |
|---|---|---|
| Solution vs project | `.sln`/`.slnx` groups `.csproj` files; projects reference each other | "dotnet sln", "project references" |
| Clean-ish layering | Domain knows nothing; Application holds use cases; Infrastructure holds EF; Api is the entry point | "common web application architectures" |
| Dependency injection | Constructor injection; lifetimes; why `DbContext` is scoped | "dependency injection in ASP.NET Core" |
| `DbContext` | Unit of work + change tracker; one per request; not thread-safe | "DbContext lifetime configuration" |
| Migrations | C# files that describe schema changes; applied with `dotnet ef` | "EF Core migrations overview" |
| Configuration | `appsettings.json`, environment variables, user-secrets, precedence order | "configuration in ASP.NET Core", "safe storage of app secrets" |
| Laravel mapping | Eloquent model ≈ entity, migration ≈ migration, service container ≈ DI, `.env` ≈ user-secrets/env vars | — |

## Paste into Claude Code

```text
We're starting Giliran Module 1 (week 1): foundation. Read CLAUDE.md and docs/modules/module-01-foundation.md.

Run this module as my mentor:
- First, ask me 3 warm-up questions about DI lifetimes, DbContext, and migrations to find my gaps, and explain whatever I get wrong.
- Then guide me through the tasks in order. Scaffold the [CLAUDE MAY SCAFFOLD] parts and explain the non-obvious lines. For [YOU WRITE] parts, explain the approach and wait for my code, then review it.
- Before we design the entities, make me draw the ticket status state machine in text and challenge it.
- Finish each session with /wrap-up behaviour: update docs/learning-log.md.
Don't move on until the current task's check passes.
```

## How Claude should run this module

- Session A: tasks 1–3. Session B: tasks 4–6. Session C: tasks 7–8, acceptance checks, quiz.
- Keep Program.cs small and explained. No extra libraries beyond what's listed.
- When Zarif designs entities, push on: what's required, max lengths, what's unique, what's an
  enum, what needs an index, and what belongs to "today's queue" versus forever.

## Tasks

### 1. Create the solution [CLAUDE MAY SCAFFOLD]

- `dotnet new sln`, four `src/` projects (`classlib` for Domain, Application, Infrastructure; `webapi` for Api)
  and two test projects (`xunit`).
- Add project references so that: Api → Application, Infrastructure; Application → Domain;
  Infrastructure → Application, Domain.
- Add a `Directory.Build.props` with `<Nullable>enable</Nullable>`, `<ImplicitUsings>enable</ImplicitUsings>`,
  `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`.
- `.gitignore` (`dotnet new gitignore`), `.editorconfig`.

**Check:** `dotnet build` succeeds. Ask Claude: "If Domain referenced Infrastructure, what would go wrong?"

### 2. Docker compose with SQL Server [CLAUDE MAY SCAFFOLD]

- `docker-compose.yml` with the official SQL Server image (`mcr.microsoft.com/mssql/server`, 2022 or
  2025 tag — have Claude check the current one), a named volume, a healthcheck, and the SA password
  from an `.env` file that is git-ignored (commit an `.env.example`).
- If you're on an ARM Mac, ask Claude about the SQL Server image and the alternatives (Azure SQL Edge
  is retired; check what works today).

**Check:** you can connect with Azure Data Studio, DBeaver, or `sqlcmd`.

### 3. Domain entities [YOU WRITE]

Design these in `Giliran.Domain`:

- `Clinic` (name, slug, time zone id, ticket prefix like "A", opening hours)
- `Room` (name like "Room 2", belongs to a clinic, active flag)
- `Doctor` (name, belongs to a clinic, optional default room)
- `Ticket` (the heart of the app — see below)
- `TicketStatus` enum

For `Ticket`, decide and justify:

- Id: `Guid` or `int`? (Hint: the patient's link must not be guessable, but is the Id the right place for that?)
- `ServiceDate` (a `DateOnly` in the clinic's time zone) and `Number` (1, 2, 3...) — so "A012" is the
  prefix plus the number, and numbering restarts each day without deleting anything.
- Patient name and phone (lengths, required?)
- `Status`, `RoomId` (nullable), `CreatedAt`, `CalledAt`, `CompletedAt`
- Leave the concurrency token for Module 3. You'll add it then and see the migration it makes.

Before writing code, write the state machine as text and have Claude challenge it, for example:

```
Waiting --call--> Called --done--> Done
Called --no-show--> NoShow
Waiting --skip--> Skipped --recall--> Called
NoShow --recall--> Called
```

Put methods on `Ticket` that enforce it (`Call(roomId, now)`, `MarkDone(now)`, ...) and throw a domain
exception on an illegal move. This keeps rules out of controllers.

**Check:** a few unit tests in `Giliran.UnitTests` for illegal transitions (e.g. `Done` → `Called` throws).

### 4. DbContext and configuration [YOU WRITE with hints]

- `GiliranDbContext` in Infrastructure with `DbSet`s.
- One `IEntityTypeConfiguration<T>` class per entity (Fluent API, not attributes on domain classes — ask Claude why).
- Store `TicketStatus` as a string (`HasConversion<string>()`), with a max length.
- A **unique index** on `(ClinicId, ServiceDate, Number)`. Remember this index; it matters in Module 3.
- An index that makes "next waiting ticket for this clinic today" fast. Ask yourself which columns, in what order.

### 5. Wire up the API [CLAUDE MAY SCAFFOLD, you explain]

- `AddDbContext` with the SQL Server provider and connection string from configuration.
- Connection string in user-secrets (`dotnet user-secrets set ...`), not appsettings.
- `GET /health` using built-in health checks, including a DB check.
- Built-in OpenAPI (`Microsoft.AspNetCore.OpenApi`) with Scalar UI in development.

**Explain back:** what lifetime does `AddDbContext` register, and why does that matter for a web request?

### 6. First migration [YOU RUN, then read]

- `dotnet ef migrations add InitialCreate ...` and `dotnet ef database update ...`
- **Read the generated migration.** Find your unique index and your string enum column in it.
- Look at the table in your SQL client.

### 7. Dockerfile for the API and compose it [CLAUDE MAY SCAFFOLD]

- Multi-stage Dockerfile (sdk image to build, aspnet image to run).
- Add the API to compose, depending on SQL Server's healthcheck.
- Decide how the migration gets applied locally (for now, `Database.MigrateAsync()` in Development only
  is fine; Module 6 changes this for production — ask Claude why).

### 8. GitHub Actions CI [CLAUDE MAY SCAFFOLD, you explain every step]

- `.github/workflows/ci.yml`: on pull request and push to main; `actions/setup-dotnet` with .NET 10;
  restore, build (Release), test.
- Add `dotnet format --verify-no-changes` as a lint step.

**Explain back:** what triggers the workflow, what runs on which runner, and why we restore separately.

## Acceptance checks

- [ ] `dotnet build` and `dotnet test` pass locally with no warnings.
- [ ] `docker compose up` brings up SQL Server and the API; `GET /health` returns Healthy.
- [ ] The `Tickets` table has the unique index on `(ClinicId, ServiceDate, Number)`.
- [ ] Unit tests cover at least 3 illegal status transitions.
- [ ] CI is green on your first PR; there's a CI badge in the README.
- [ ] No secrets in git (`git log -p | grep -i password` shows nothing real).

## Senior engineer gotchas

- **`DbContext` is not thread-safe.** One per request (scoped). Never make it a singleton or share it
  across `Task.WhenAll`. This comes back hard in Module 3.
- **Dates.** Store instants in UTC. Which *day* a ticket belongs to is a business question answered in
  the clinic's time zone (`Asia/Kuala_Lumpur`, UTC+8). A ticket at 7:30 AM Malaysian time is 11:30 PM
  the previous day in UTC.
- **Don't expose entities from the API.** Return DTOs. Otherwise a new column leaks to the public.
- **Don't add a generic repository over EF Core.** `DbContext` is already a unit of work and `DbSet` a
  repository. Interviewers often ask this; have an opinion.

## Interview talking points

- "I split the solution into Domain, Application, Infrastructure and Api so business rules don't depend
  on the database or the web framework; the ticket's state machine lives in the domain and is unit-tested."
- "Tickets have a service date and a per-day number with a unique index, so the queue resets every day
  without deleting history, which the daily report needs."
- "CI builds, lints and tests every PR from day one."

## Self-quiz

1. What are the three DI lifetimes and which one does `AddDbContext` use? Why?
2. Why does Domain have no reference to EF Core?
3. What does a migration contain, and what's the `__EFMigrationsHistory` table for?
4. Where should the SQL Server password live locally? In CI? In Azure?
5. Why store `ServiceDate` separately instead of deriving it from `CreatedAt` in queries?

<details><summary>Answers</summary>

1. Singleton (one for the app), scoped (one per request), transient (new each time). Scoped, because a
   `DbContext` tracks changes for one unit of work and isn't thread-safe.
2. So business rules can be tested and reasoned about without a database, and the persistence choice can
   change without touching them. The dependency points inward.
3. `Up` and `Down` methods describing schema changes, plus a model snapshot. The history table records
   which migrations have been applied to that database.
4. Locally: user-secrets or a git-ignored `.env`. CI: GitHub secrets (or none, since tests use Testcontainers).
   Azure: App Service configuration or Key Vault, ideally with managed identity instead of passwords.
5. Because the day depends on the clinic's time zone, and an indexed `ServiceDate` column makes "today's
   queue" queries simple and fast, and lets the unique index restart numbering each day.

</details>
