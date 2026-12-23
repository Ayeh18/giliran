# Giliran learning log

Claude appends an entry at the end of each session (`/wrap-up`).

## Entry template

### YYYY-MM-DD · Module N · Session A/B/C
- **Built:** 
- **Concepts learned:** 
- **What confused me (and the clarification):** 
- **Open questions:** 
- **Tests:** passing / failing (which)
- **Interview talking point, in my words:** 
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
- **What confused me (and the clarification):** Zarif: "tiada". Mentor note: the npm/execution-policy step had too much text at once. It was split into three short steps, and from now on explanations are in Bahasa Malaysia with English technical terms.
- **Open questions:**
  - Why must `dotnet-ef` match the EF Core major version? (Answered "tak pasti" today: revisit at the start of Module 1.)
- **Tests:** none yet. There are no projects in the repo; Module 1 adds the first xUnit projects.
- **Interview talking point, in my words:** "Docker kat Windows perlukan WSL2 kerana docker jalan atas linux."
  - Fuller version to practise saying: "The SQL Server image is a Linux container, and Linux containers need a Linux kernel. WSL2 runs a real Linux kernel in a lightweight VM, and Docker Desktop runs its engine there. You can see it in `docker version`: the client is `windows/amd64` and the server is `linux/amd64`."
- **Next session starts with:** Module 1 warm-up (DI lifetimes, `DbContext`, migrations), then Task 1: create the solution. Recap question first: why did we pin `dotnet-ef` to 10?

---
