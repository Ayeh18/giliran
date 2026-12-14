# Module 0 — How to learn with Claude Code (read once, 20 minutes)

## The trap to avoid

Claude Code can build all of Giliran in a weekend. If it does, you'll have a repo you can't defend.
In an interview, "walk me through how Call next stays safe under concurrency" separates people who
built it from people who prompted it. These modules are designed so that **you write the parts an
interviewer will ask about**, and Claude writes the boilerplate that nobody asks about.

## The split

| You write | Claude may scaffold |
|---|---|
| Domain entities and their rules | `.csproj`, solution files, `docker-compose.yml` |
| Queue logic: join, call next, skip, recall, no-show, done | DTOs, mapping, validation attributes |
| The concurrency handling and its parallel test | GitHub Actions YAML (you then explain each step) |
| JWT issuing, refresh-token rotation | Program.cs wiring (you then explain each line) |
| SignalR group design and who-gets-what | CSS, layout, component skeletons |
| Estimated wait calculation | Azure CLI / portal walkthroughs |
| React hooks that connect SignalR to TanStack Query | Seed data |

If you're tired and want to move: say **"just do it"**. Claude will write it, then ask you one
question about it. Answer that question before you commit.

## The loop for every task

1. **Understand.** Ask Claude to explain the concept. Use `/explain`.
2. **Predict.** Before running anything, say what you expect to happen. Being wrong here is where
   learning happens.
3. **Attempt.** Write it yourself. Give it 15 minutes before asking for help.
4. **Hint, don't solve.** `/hint` gives level 1, then 2, then 3.
5. **Test.** Write a test that would fail if your code were wrong. Run it.
6. **Review.** `/review`. Fix the `blocking` and `should fix` items.
7. **Explain back.** Tell Claude in two or three sentences what you built and why. If you can't,
   you're not done.
8. **Log it.** `/wrap-up`.

## Git habits that also look good on GitHub

- One branch per module session: `feat/m03-call-next-concurrency`.
- Small commits with clear messages: `test: add parallel call-next test (fails without row version)`.
- Open a PR into `main` for each module and merge it yourself after CI is green. Employers click on
  PRs; a PR with a clear description and green checks is itself a portfolio piece.
- Write a short decision record (ADR) in `docs/decisions/` when you pick between real options
  (optimistic vs pessimistic locking, JWT vs cookie auth). Two or three paragraphs is enough.

## Tips for prompting Claude Code well

- Give it the error output, not your summary of the error.
- Say what you already tried.
- Ask "why" questions: "Why is `DbContext` scoped and not a singleton?"
- Ask for comparisons with what you know: "How is this different from Laravel's `lockForUpdate()`?"
- When Claude says something about a .NET or Azure version, ask "are you sure that's current? check".
- If Claude starts writing a [YOU WRITE] task, say "stop, I'll write that, give me a hint instead".

## Before week 1, check your machine

- .NET 10 SDK (`dotnet --version` shows 10.x)
- Docker Desktop running
- Node.js LTS and npm
- EF Core tools: `dotnet tool install --global dotnet-ef`
- An IDE: Rider, Visual Studio, or VS Code with the C# Dev Kit
- A GitHub account and Azure account (the Azure one isn't needed until week 6)
