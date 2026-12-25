# Giliran learning log

Claude appends an entry at the end of each session (`/wrap-up`).

## Entry template

### YYYY-MM-DD · Module N · Session A/B/C
- **Built:** 
- **Key decisions:** 
- **Concepts learned:** 
- **Tests:** passing / failing (which)
- **Interview talking point:** 
- **Next session starts with:** 

---

### 2026-12-23 · Module 0 · Session A
- **Built:** No app code yet (Module 0 is setup). Set up the Windows 11 dev machine and checked that each tool works:
  - WSL2 (`wsl --install --no-distribution`), then a reboot
  - .NET 10 SDK 10.0.405 (runtimes 10.0.16: `Microsoft.NETCore.App`, `Microsoft.AspNetCore.App`, `Microsoft.WindowsDesktop.App`)
  - Node.js 26.15.1 LTS, npm 11.21.3
  - Docker Desktop 4.103.0 (engine 29.10.2 running on `linux/amd64` through WSL2)
  - `dotnet-ef` 10.0.16, pinned with `--version "10.*"` (11.x is out and is built for .NET 11)
  - VS Code C# Dev Kit (it also installed the C# extension and the .NET Install Tool)
  - Smoke tests: `docker run hello-world`, a throwaway `dotnet new console` app, and a pre-pull of
    `mcr.microsoft.com/mssql/server:2025-CU11-GDR1-ubuntu-24.04` for Module 1
- **Concepts learned:**
  - SDK vs runtime. ASP.NET Core is a *shared framework* in `C:\Program Files\dotnet\shared\`, installed once per machine (no `node_modules`).
  - SDK version `10.0.405` (feature band 4, patch 05) is separate from runtime version `10.0.16`. EF Core patch versions follow the runtime.
  - A process copies PATH when it starts, so open a new terminal (or restart VS Code) after installing a tool.
  - PowerShell execution policy `Restricted` blocks `npm.ps1`. Fixed with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
  - Docker is a client plus an engine that talk over an HTTP API. On Windows the engine runs on Linux inside WSL2.
  - Images have registry/name:tag and are made of layers. Pin an exact tag, not `latest`.
  - `.csproj` ≈ `package.json` + `tsconfig.json`: `TargetFramework`, `ImplicitUsings`, `Nullable` (≈ `strictNullChecks`). `restore` ≈ `npm install`, using a global NuGet cache.
  - Top-level statements: `Program.cs` can be a single line.
  - Build output: `.dll` = my code as IL; `.exe` = Windows launcher; `.pdb` ≈ source maps. C# → IL at build time, JIT → machine code at run time, so the same `.dll` runs on Linux (`dotnet App.dll`).
- **Tests:** none yet. There are no projects in the repo; Module 1 adds the first xUnit projects.
- **Interview talking point:** "The SQL Server image is a Linux container, and Linux containers need a Linux kernel. WSL2 runs a real Linux kernel in a lightweight VM, and Docker Desktop runs its engine there. You can see it in `docker version`: the client is `windows/amd64` and the server is `linux/amd64`."
- **Next session starts with:** Module 1, Task 1: create the solution.

---

### 2026-12-25 · Module 1 · Session A
- **Built:** Task 1, the solution scaffold, on branch `feat/m01-foundation`:
  - `Giliran.slnx` with `src/` (Api, Application, Domain, Infrastructure) and `tests/` (UnitTests, IntegrationTests)
  - Project references: Api → Application, Infrastructure; Application → Domain; Infrastructure → Application, Domain; UnitTests → Domain; IntegrationTests → Api
  - `Directory.Build.props` sets `Nullable`, `ImplicitUsings` and `TreatWarningsAsErrors` for every project
  - `.gitignore` (`dotnet new gitignore`) and `.editorconfig` (`dotnet new editorconfig`)
  - `dotnet build` passes with 0 warnings, and `dotnet format --verify-no-changes` passes
- **Key decisions:**
  - **Minimal APIs, not controllers.** It's the .NET 10 template default, recommended for new projects, and close to Express. Endpoints will be grouped in one file per feature.
  - **xUnit v3** via `dotnet new xunit3 --test-runner vstest`. The built-in `xunit` template still ships xUnit v2 (last release January 2025). VSTest, because the MTP default needs a `global.json` opt-in before `dotnet test` works on .NET 10.
  - **`.editorconfig`: `insert_final_newline = true`.** The template's `false` conflicts with Microsoft's own project templates.
  - The learning log stays in the repo, with important points only.
- **Concepts learned:**
  - A solution is just a list of projects (`dotnet sln add`). Dependencies live in each `.csproj` as `<ProjectReference>`. A project missing from the solution is silently skipped by `dotnet build` and `dotnet test`.
  - The compiler enforces the layering: Domain references nothing, and a Domain → Infrastructure reference would be circular and break the build. MSBuild builds in dependency order (Domain first, IntegrationTests last).
  - `Microsoft.NET.Sdk.Web` brings in ASP.NET Core as a shared framework. `Program.cs` has two phases: register services before `Build()`, then middleware and endpoints after it. `app.Run()` starts Kestrel, because the app is the web server.
  - `ImplicitUsings` generates `global using` lines in `obj/`. `Nullable` ≈ TypeScript `strictNullChecks`, and EF Core reads `?` to decide between `NULL` and `NOT NULL` columns.
  - CS8618 (non-nullable property never set) can be fixed with `?`, `required`, or a constructor or default value. Each one is a design decision, not just a way to silence the error.
  - Templates freeze package versions at SDK release time, so check NuGet (xUnit v2 vs v3; `Microsoft.AspNetCore.Mvc.Testing` is already 11.x, so pin 10.x in Module 3).
  - Git: fast-forward merge; `.gitignore` only affects untracked files (`git rm --cached` stops tracking); `git reset HEAD~2` keeps the changes, while `--hard` destroys them.
- **Tests:** 2 passing (the template sample tests in UnitTests and IntegrationTests).
- **Interview talking point:** "I split the solution into Domain, Application, Infrastructure and Api projects. The project references enforce the dependency rule at compile time: Domain references nothing, so business rules like the ticket state machine can be unit-tested without a database."
- **Next session starts with:** Module 1 Task 2 (Docker Compose + SQL Server 2025, with the SA password in a git-ignored `.env`), then Task 3: draw the ticket state machine in text before writing any entity. Quick recap first: why `dotnet-ef` is pinned to version 10.

---
