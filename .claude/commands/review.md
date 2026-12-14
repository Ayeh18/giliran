---
description: Review my changes like a senior engineer reviewing a PR
---
Review my current changes (`git diff` against main, plus untracked files) as a senior engineer would review a pull request from a mid-level developer who is new to .NET.

1. Run the build and the relevant tests first and report the results.
2. List findings grouped and labelled `blocking`, `should fix`, or `nit`. For each: file and line, what's wrong, why it matters (correctness, security, concurrency, performance, readability), and a hint toward the fix — not the full fix unless it's a nit.
3. Specifically check: async/await misuse, missing CancellationToken, DbContext lifetime, N+1 queries, missing authorization, unvalidated input, SignalR messages sent before the save succeeds, secrets in code, and tests that can't actually fail.
4. Say what was done well (be specific).
5. End with one question that checks I understand the most important part of this change.
