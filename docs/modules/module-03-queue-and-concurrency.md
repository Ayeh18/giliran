# Module 3 — Queue logic and the "Call next" concurrency problem

**Week 3 · about 8 hours (plan for 9 to 10 if you do the optional experiment)**
**Done when:** the parallel "Call next" test passes 50 runs in a row, **and** you've seen it fail
without the fix.

> This is the module that gets you hired. Take it slowly. Everything here should end up in your own
> words in the README's "Interesting problems I solved" section and in your interview answers.

## Why employers care

Most CRUD apps quietly break when two users do the same thing at the same moment. Showing that you
noticed a race condition, reproduced it with a test, fixed it with the database's own guarantees, and
can explain the trade-offs between optimistic and pessimistic approaches is a mid-level signal. You
solved the same class of problem for stock in HighTech Store; this is the .NET version, with proof.

## Learning goals

- Implement the queue use cases (join, call next, no-show, skip, recall, done) with rules in the domain.
- Explain a race condition precisely: which two operations interleave, and what goes wrong.
- Reproduce a race in an integration test with parallel HTTP requests and a start gate.
- Fix it with EF Core optimistic concurrency (SQL Server `rowversion`) and a bounded retry.
- Explain the alternative (pessimistic locking with `UPDLOCK, READPAST`) and when you'd pick it.
- Find and fix the *second* race nobody asks about: two patients joining at once and getting the same number.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Race condition / lost update | Two requests read the same state, both decide, both write; one decision is wrong | "lost update problem" |
| Optimistic concurrency | Don't lock; detect conflicts at write time by checking a version | "EF Core handling concurrency conflicts" |
| `rowversion` | SQL Server column that changes automatically on every update of the row | "rowversion (Transact-SQL)" |
| Concurrency token in EF Core | `.IsRowVersion()` / `[Timestamp]`; EF adds `AND RowVersion = @original` to the `UPDATE` and throws `DbUpdateConcurrencyException` when 0 rows change | "concurrency tokens EF Core" |
| Change tracker | After a failed save, tracked entities hold stale values; `ChangeTracker.Clear()` or a new context before retrying | "EF Core change tracking" |
| Pessimistic locking | Lock rows when reading: `UPDLOCK` (hold an update lock), `READPAST` (skip locked rows), `ROWLOCK` | "table hints (Transact-SQL)" |
| Isolation levels | READ COMMITTED (default), what it does and doesn't protect against | "SET TRANSACTION ISOLATION LEVEL" |
| Unique index as a guard | The database rejects duplicates even when your code has a race; SQL errors 2601/2627 | "unique index" |
| Laravel mapping | `lockForUpdate()` ≈ `UPDLOCK`; an `updated_at`/version check in `where` ≈ optimistic concurrency | — |

## Paste into Claude Code

```text
We're starting Giliran Module 3 (week 3): queue logic and Call next concurrency. Read CLAUDE.md and docs/modules/module-03-queue-and-concurrency.md carefully, all of it.

This is the most important module for my interviews, so be a demanding mentor:
- Before any code, make me explain the Call next race in my own words as a timeline of two requests (T1, T2) against the database. Correct me until it's precise.
- I write the queue service, the naive Call next, the parallel test, the row-version fix and the retry loop. You give hints in levels and review. Do not write these for me unless I say "just do it".
- Insist on the order: naive implementation -> parallel test -> watch it FAIL -> fix -> watch it PASS -> run it 50 times. If the test passes against the naive code, help me make the race reproducible (start gate, more parallelism, a test-only delay hook) rather than accepting a test that can't fail.
- After the fix, show me the actual SQL EF generates for the UPDATE (enable logging) and ask me to point at the line that makes it safe.
- Then walk me through the join-numbering race and the per-ticket conflict (409), and help me write ADR 0002 comparing optimistic and pessimistic approaches.
- Scaffold only: endpoint DTOs, the test data builder, and logging config.
```

## How Claude should run this module

- **Session A (2.5 h):** tasks 1–3 — queue use cases and endpoints, with the naive Call next.
- **Session B (3 h):** tasks 4–6 — the parallel test, watch it fail, fix with row version + retry.
- **Session C (3 h):** tasks 7–9 — join race, per-ticket 409s, 50-run proof, ADR. Task 10 optional.
- Quiz Zarif with "what if" questions throughout: what if the retry count is 1? What if two staff call
  to the *same* room? What if the DB is slow? What if there are 20 staff?
- If Zarif's test can't fail, that's the lesson of the day, not an annoyance. Don't move on.

---

## Tasks

### 1. Queue use cases in the domain and application layers [YOU WRITE]

Using the `Ticket` state methods from Module 1, write a `QueueService` in Application:

| Use case | Who | Rule |
|---|---|---|
| `JoinAsync(clinicSlug, name, phone)` | Patient (anonymous) | Clinic must be open. New ticket gets today's next number. Returns ticket code (A012) and a private access token. |
| `CallNextAsync(roomId)` | Staff | Oldest `Waiting` ticket for the clinic today becomes `Called` to that room. Empty queue → "nothing to call". |
| `MarkNoShowAsync(ticketId)` | Staff | Only from `Called`. |
| `SkipAsync(ticketId)` | Staff | `Waiting` → `Skipped` (patient stepped out; keeps them out of call-next). |
| `RecallAsync(ticketId, roomId)` | Staff | `Skipped` or `NoShow` → `Called`. |
| `MarkDoneAsync(ticketId)` | Doctor or Staff | Only from `Called`. Doctor only for their room. |

Patient access token: generate 32 random bytes (`RandomNumberGenerator`), return it once as a
URL-safe string, **store only its SHA-256 hash** (same idea as refresh tokens). The ticket link is
`/t/{ticketId}?k={token}` or similar. Ask Claude why a `Guid` id alone isn't a secret.

### 2. Endpoints [split]

- [CLAUDE MAY SCAFFOLD] DTOs, route groups, OpenAPI annotations.
- [YOU WRITE] Wiring the endpoints to `QueueService` with the right policies, and mapping results:
  - success → 200 with the ticket DTO
  - illegal transition → 409 `ProblemDetails`
  - empty queue on call-next → 404 or 204 (decide, be consistent, document it)
  - ticket not in your clinic → 404 (not 403 — ask why)

### 3. Naive "Call next" [YOU WRITE — deliberately naive]

Write the obvious version first:

```text
1. Load the oldest Waiting ticket for (clinic, today), ordered by Number
2. ticket.Call(roomId, now)
3. SaveChangesAsync()
```

Commit it on its own: `feat: naive call-next (has a race, fixed in next commits)`. Yes, commit the bug.
The history of "bug → test that catches it → fix" is something you can show an interviewer.

### 4. Explain the race before testing it [YOU WRITE, in `docs/decisions/0002-...md` draft]

Write the timeline. Something like:

```text
T1 (Staff at Room 1)                     T2 (Staff at Room 2)
SELECT oldest Waiting -> A012
                                         SELECT oldest Waiting -> A012
UPDATE A012 SET Called, Room 1  (ok)
                                         UPDATE A012 SET Called, Room 2  (ok, overwrites)
Response: "A012 to Room 1"               Response: "A012 to Room 2"
```

Two screens now call A012, the TV shows Room 2, the patient walks to one room, the other doctor waits
for nobody, and A013 waits longer. Note: READ COMMITTED doesn't prevent this — both reads see committed
data. Make Claude confirm your timeline is precise before going on.

### 5. The parallel test — make it FAIL first [YOU WRITE]

In `Giliran.IntegrationTests`, tagged `[Trait("Category", "Concurrency")]`.

**Arrange**
- Seed one clinic, `N` rooms (start with N = 10), and `M` waiting tickets for today (M = 30).
- Get one authenticated staff `HttpClient` (it's thread-safe; reuse it).

**Act** — fire all requests at the same moment using a start gate:

```csharp
var gate = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);

var tasks = rooms.Select(async room =>
{
    await gate.Task;   // everyone waits here...
    return await client.PostAsJsonAsync($"/api/queue/call-next", new { roomId = room.Id });
}).ToArray();

gate.SetResult();      // ...then all go at once
var responses = await Task.WhenAll(tasks);
```

**Assert** — think carefully about what "correct" means. At least:
1. Every response is 200 (or, later, a deliberate 409 — see task 6).
2. The ticket ids returned in the 200 responses are all **distinct**.
3. In the database (new `DbContext` from the factory's service provider): the number of `Called`
   tickets equals the number of 200 responses, each with a different room.
4. The called tickets are the *oldest* ones (numbers 1..k), so fairness isn't broken.

**Now run it against the naive code. It should fail.** If it passes:
- Run it 20 times in a loop. Races are probabilistic.
- Increase N.
- Add a **test-only delay hook**: an `IQueueTestHooks` interface with a no-op default, called between
  the read and the save; in the test, replace it in `ConfigureTestServices` with one that awaits
  `Task.Delay(50)`. This widens the window so the race happens every time. This is called fault
  injection, and it's a legitimate, explainable technique.

Commit the failing test (mark it with a skip reason only if CI must stay green between commits — better,
keep the bug and the test on the same branch and fix before merging).

### 6. Fix: row version + bounded retry [YOU WRITE]

**Part A — concurrency token.**
- Add `public byte[] RowVersion { get; private set; } = default!;` to `Ticket`, configured with
  `.IsRowVersion()` in its `IEntityTypeConfiguration`.
- Add a migration. Read it: the column type is `rowversion`.
- Turn on EF Core SQL logging and run call-next once. Find the generated SQL. It looks like:
  `UPDATE [Tickets] SET ... WHERE [Id] = @p AND [RowVersion] = @p_original;` followed by a row-count check.
  **Point at the part that makes it safe** and explain it to Claude.

**Part B — handle the conflict.** Now the loser of the race gets `DbUpdateConcurrencyException`
instead of silently overwriting. The loser should not fail; it should call the *next* patient.

Write a retry loop in `CallNextAsync`:

```text
for attempt in 1..MaxAttempts:
    clear stale tracked state            // why? what goes wrong without this?
    load oldest Waiting ticket           // empty -> return "nothing to call"
    ticket.Call(roomId, now)
    try: save, return ticket
    catch DbUpdateConcurrencyException:
        log at Information with attempt number
        small random delay (jitter)      // why random?
return conflict (409 "Queue is busy, try again")
```

Questions to answer before Claude reviews it:
- What's a sensible `MaxAttempts`? With N staff pressing at once, in the worst case how many attempts
  might the unluckiest one need? (Hint: each round, at least one caller wins.)
- Why must you clear the change tracker (or use a fresh `DbContext`) between attempts?
- If you have `EnableRetryOnFailure` configured on the SQL Server provider, does it retry
  `DbUpdateConcurrencyException`? (No — it retries transient faults like dropped connections. Ask Claude
  to show you the difference, and what changes if you ever add an explicit transaction.)

**Run the test again. It should pass.** Then go back to the naive code for one run (stash the fix) and
watch it fail again. Now you *know* your test proves something.

### 7. The second race: two patients join at once [YOU WRITE]

`Number = MAX(Number) + 1` has the same read-then-write race. Two patients scanning the QR at the
same second both get A013.

- Write a parallel **join** test first (20 joins at once; assert 20 distinct numbers, 1..20, no gaps).
- Your unique index on `(ClinicId, ServiceDate, Number)` from Module 1 turns the silent bug into an
  exception (`DbUpdateException` wrapping SQL error 2601 or 2627). Good: the database is your last line
  of defence. But patients shouldn't see errors.
- Pick a fix and justify it:
  - **a)** Catch the unique-violation and retry with the next number (simple; fine at clinic scale).
  - **b)** A `QueueDay` row per (clinic, date) holding `LastNumber`, incremented atomically in one
    statement: `UPDATE QueueDays SET LastNumber = LastNumber + 1 OUTPUT inserted.LastNumber WHERE ...`
    (no race window at all; one extra table).
  - **c)** A `QueueDay` row with its own row version and optimistic retry (same pattern as task 6).
- Ask Claude which one a senior engineer would choose here and why. There's no single right answer;
  there is a wrong one (doing nothing).

### 8. Per-ticket conflicts → 409 [YOU WRITE]

With row versions on `Ticket`, other races are now detected for free: staff marks A012 no-show at the
same moment the doctor marks it done. One wins; the other gets `DbUpdateConcurrencyException`.

- Don't retry these blindly (the user's decision was based on stale state). Return **409 Conflict**
  with a `ProblemDetails` like "This ticket was just updated by someone else. Refresh and try again."
- Write a test: two parallel requests on the same ticket, one "done" and one "no-show"; assert exactly
  one 200 and one 409, and the DB shows the winner's state.
- Stretch: return the row version as an `ETag` and require `If-Match` on ticket actions, so the client's
  *view* is checked too, not just the server's read. Ask Claude to explain the difference.

### 9. Prove it: 50 runs in a row [YOU RUN]

```bash
for i in $(seq 1 50); do
  dotnet test tests/Giliran.IntegrationTests --no-build --filter "Category=Concurrency" || { echo "FAILED on run $i"; break; }
done
```

Or add a `[Theory]` with 50 cases for the call-next test, reusing one container. Record the result
(and the time it took) in your learning log and in the PR description.

### 10. Optional experiment: the pessimistic version [YOU WRITE, on a separate branch]

Implement call-next as one atomic statement:

```sql
WITH next AS (
    SELECT TOP (1) *
    FROM Tickets WITH (UPDLOCK, READPAST, ROWLOCK)
    WHERE ClinicId = @clinicId AND ServiceDate = @today AND Status = 'Waiting'
    ORDER BY Number
)
UPDATE next
SET Status = 'Called', RoomId = @roomId, CalledAt = @now
OUTPUT inserted.Id;
```

- Ask Claude how to run this safely from EF Core with parameters (interpolated `SqlQuery`/
  `ExecuteSql` APIs parameterise for you; never string-concatenate).
- Run the same parallel test against it. Then compare under N = 2, 5, 20 callers: retries, 409s, time.
- Notice the trade-off: the SQL version has no retries and no 409s, but the state-transition rule now
  lives in SQL as well as in `Ticket.Call`. Two places to keep in sync.

### 11. Write ADR 0002 [YOU WRITE]

`docs/decisions/0002-call-next-concurrency.md`, about a page:
- **Context:** the race (your timeline from task 4).
- **Options:** naive; optimistic (row version + retry); pessimistic (UPDLOCK/READPAST); serialising in
  the app (a lock or queue in memory — why this breaks with 2 servers).
- **Decision:** what you chose and why. At clinic scale (2–4 staff), optimistic is simple, keeps rules
  in the domain, and retries are rare.
- **Consequences:** retries under high contention; the test that proves it; what you'd change at scale.

## Acceptance checks

- [ ] All six queue actions work through the API with correct status codes.
- [ ] Git history shows: naive call-next → failing parallel test → fix.
- [ ] The parallel call-next test fails against the naive code and passes with the fix.
- [ ] It passes 50 runs in a row (result recorded in the PR description).
- [ ] Parallel join test: 20 joins → 20 distinct consecutive numbers.
- [ ] Parallel same-ticket actions → exactly one 200, one 409.
- [ ] You can show the generated `UPDATE ... WHERE ... AND [RowVersion] = @...` SQL and explain it.
- [ ] ADR 0002 written.
- [ ] `/quiz 3` scored "strong" on at least 4 of 6.

## Senior engineer gotchas

- **A concurrency test that can't fail is worse than none.** It gives false confidence. Always see red first.
- **Don't share a `DbContext` across parallel tasks in a test.** Go through HTTP (each request gets its
  own scope), or create a scope per task. Sharing one will throw "A second operation was started on this
  context instance..." — a different bug from the one you're testing.
- **`lock` in C# doesn't fix this.** It works on one server process only. In Module 6 you could scale
  to 2 instances, and a deploy briefly runs old and new side by side. The database is the shared truth;
  enforce it there.
- **Unbounded retries are a bug.** Always cap them and return a clear 409 when exhausted.
- **Broadcast after save.** In Module 4 you'll push SignalR updates. Only push after `SaveChangesAsync`
  succeeds, or a losing attempt will announce a patient it didn't actually call.
- **Ordering by `CreatedAt` vs `Number`.** Two tickets can share a timestamp; `Number` is unique per day.
  Order by the thing that is guaranteed unique.
- **Same room, two staff.** Should a room be able to have two `Called` tickets at once? Decide the rule.
  If not, consider a filtered unique index (one active ticket per room) and test it. Ask Claude to check
  what SQL Server's filtered index predicates allow.

## Interview talking points

Practise saying these out loud until they take under a minute each.

- **The story (STAR):** "In Giliran, two front-desk staff could press Call next at the same moment. Both
  requests read the same oldest waiting ticket and both updated it, so two rooms called the same patient.
  I wrote an integration test that fires parallel requests through a start gate against a real SQL Server
  in Testcontainers and saw it fail. I added a `rowversion` concurrency token: EF Core now includes the
  original version in the `UPDATE`'s `WHERE` clause, so the loser updates zero rows and gets a
  `DbUpdateConcurrencyException`. I catch that, clear the change tracker, and retry with the next patient,
  up to a limit. The test now passes 50 runs in a row and runs in CI on every PR."
- **Trade-offs:** "Optimistic concurrency is cheap when conflicts are rare, which they are with a few
  staff. Under heavy contention, retries pile up; then I'd use a single atomic `UPDATE` with `UPDLOCK,
  READPAST` so callers skip locked rows instead of colliding. I tried both and wrote an ADR."
- **The bonus race:** "The same pattern hit ticket numbering when two patients joined at once. A unique
  index turned the silent duplicate into an error, and an atomic counter fixed it."
- **Why not a C# lock:** "It only works inside one process; the database is the only thing all instances share."

## Self-quiz

1. Describe the call-next race as a timeline. Why doesn't READ COMMITTED prevent it?
2. What exactly does EF Core do differently when a property is a concurrency token?
3. Why do you need to clear the change tracker before retrying?
4. Your parallel test passes against the naive code. What do you do?
5. When would you choose `UPDLOCK, READPAST` over optimistic concurrency?
6. Two patients join at once and get the same number. What stopped it from being silent, and how did you fix it?
7. Why is a C# `lock` or `SemaphoreSlim` not a real fix?
8. Staff marks no-show while the doctor marks done. What should each person see?

<details><summary>Answers</summary>

1. T1 reads A012, T2 reads A012, T1 updates, T2 updates (overwrites). Both reads see committed data, and
   READ COMMITTED doesn't hold read locks until the end, so nothing stops the second update.
2. It adds the original value to the `UPDATE`'s `WHERE` clause and checks the affected row count; if it's
   0, someone else changed the row, so it throws `DbUpdateConcurrencyException`. With `rowversion`, SQL
   Server changes the value on every update automatically.
3. The failed entity is still tracked with stale values and its old row version; querying again may
   return the tracked (stale) instance, and saving would fail again or save wrong data.
4. Don't trust it. Run it many times, raise parallelism, use a start gate, and inject a delay between
   read and write with a test-only hook until it fails reliably. Then fix.
5. High contention (many callers grabbing from the same queue), where optimistic retries waste work; or
   when you want each caller to get a result in one round trip. `READPAST` makes callers skip rows locked
   by others instead of waiting.
6. The unique index on (clinic, date, number) raised an error. Fixed with an atomic counter (or retry on
   unique violation).
7. It's per process. Multiple instances, or old and new instances during a deploy, don't share it.
8. The first to save wins and gets 200. The other gets 409 with a message to refresh; their UI reloads
   the ticket and shows its real state.

</details>
