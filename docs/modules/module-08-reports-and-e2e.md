# Module 8 — Daily report with a chart, and a Playwright end-to-end test

**Week 8 · about 8 hours**
**Done when:** the daily report page shows real figures with a chart, and a Playwright test of the
join-to-done flow runs in CI.

## Why employers care

Reporting queries show you can write efficient SQL through EF Core, not just CRUD. A real end-to-end
test in CI, with two browsers talking through SignalR, is something few junior portfolios have.

## Learning goals

- Write aggregate queries in LINQ that translate to efficient SQL, and read the generated SQL and query plan.
- Handle time zones in reporting (hour of day in Malaysia time, not UTC).
- Cache results that can't change (past days) with `IMemoryCache`.
- Draw a clear chart in React.
- Write a Playwright test with two browser contexts and run it in GitHub Actions with a real API and database.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| LINQ `GroupBy` translation | What EF Core can turn into `GROUP BY`, and what forces client evaluation | "EF Core complex query operators GroupBy" |
| `AsNoTracking` | Read-only queries skip the change tracker | "tracking vs no-tracking queries" |
| Query plans | Index seeks vs scans; covering indexes | "execution plan SQL Server", "covering index" |
| Time zones | Malaysia is UTC+8 with no daylight saving; still don't hard-code, use the clinic's time zone | "TimeZoneInfo", "AT TIME ZONE" |
| `IMemoryCache` | In-process cache, expiry, cache keys | "Cache in-memory in ASP.NET Core" |
| Playwright | Browser contexts, auto-waiting `expect`, locators by role, traces | Playwright docs "browser contexts", "trace viewer" |

## Paste into Claude Code

```text
We're starting Giliran Module 8 (week 8): daily report with a chart, and a Playwright end-to-end test in CI. Read CLAUDE.md and docs/modules/module-08-reports-and-e2e.md.

Be my mentor:
- I write the report query in LINQ. Then show me the SQL EF generates and help me read the execution plan; make me decide whether an index is needed.
- Make me handle "hour of day" in the clinic's time zone and write a test where a ticket at 00:30 Malaysia time is counted on the right day and hour.
- I write the Playwright test (two browser contexts: patient and staff). You may scaffold the Playwright config and the CI job that starts SQL Server, the API and the web app.
- No sleeps in tests. If I add waitForTimeout, call it out.
```

## How Claude should run this module

- Session A: tasks 1–2 (report query + time zones). Session B: tasks 3–4 (cache + chart page).
  Session C: tasks 5–6 (Playwright locally, then in CI).

## Tasks

### 1. Report query [YOU WRITE]

`GET /api/reports/daily?date=2027-02-01` (Admin) returns:
- patients served (`Done`), no-shows and no-show rate, closed/abandoned
- average and median wait (`CalledAt - CreatedAt`), average consultation (`CompletedAt - CalledAt`)
- average wait by hour of day (local clinic time), for the chart
- busiest hour

Write it with `AsNoTracking`, project to a DTO, and **read the SQL**. If EF can't translate something
(median is a classic), decide: compute that one value in memory from a small projected list, or raw SQL.
Ask Claude which is reasonable at clinic scale.

### 2. Time zones in reports [YOU WRITE, test first]

- Group by hour in the clinic's time zone. Options: convert in SQL (`AT TIME ZONE`), shift by the
  clinic's UTC offset (fine for Malaysia, but why is it fragile in general?), or group in memory after
  fetching one day's rows (small data). Pick and justify.
- Tests: a ticket created 00:30 local time on the 2nd belongs to the 2nd and to hour 0, even though it's
  16:30 UTC on the 1st.

### 3. Indexes and caching [YOU WRITE]

- Look at the execution plan for the report on a seeded day of ~300 tickets. Is your `(ClinicId, ServiceDate, ...)` index used?
- Cache past days' reports with `IMemoryCache` (they don't change once closed). Don't cache today, or cache it briefly. Explain the key you chose.

### 4. Report page [split]

- [CLAUDE MAY SCAFFOLD] Admin report page layout, date picker, stat tiles.
- [YOU WRITE] the chart: bar chart of average wait by hour (a React chart library such as Recharts is
  fine). Label axes and units; an empty day shows an empty state, not a broken chart.
- Seed a realistic demo history (a few weeks) so the live report looks alive.

### 5. Playwright end-to-end test [YOU WRITE]

`e2e/join-to-done.spec.ts`:
1. Patient context: open the join link, fill name and phone, land on the ticket page showing A001.
2. Staff context: log in, choose Room 1, press Call next.
3. Patient page shows "It's your turn: Room 1" **without reloading**.
4. Doctor (or staff) marks it done; the patient page shows the finished state.
5. Optional: a third context on the TV page shows "A001 · Room 1".

Use `getByRole`/`getByLabel` locators and `expect(...).toHaveText` auto-waiting. Turn on traces on failure.

### 6. Run it in CI [CLAUDE MAY SCAFFOLD, you explain]

- A separate job: start SQL Server (service container or compose), apply migrations, seed, start the API
  and the built web app, install Playwright's browsers, run the test, upload the trace/report as an
  artifact when it fails.
- Keep it to one or two flows: e2e tests are slow and flaky if overused. Unit and integration tests do the heavy lifting.

## Acceptance checks

- [ ] Report numbers match a hand-checked seeded day.
- [ ] Time-zone test passes (00:30 local case).
- [ ] You can explain the report's SQL and whether it uses your index.
- [ ] Past days are cached; today is fresh.
- [ ] The Playwright test passes locally and in CI, with traces uploaded on failure.

## Senior engineer gotchas

- **Client-side evaluation can silently load whole tables.** Always check the SQL for report queries.
- **Averages hide pain.** Median and "longest wait" tell a clinic more. Mention this in interviews.
- **`waitForTimeout` is a smell.** Wait for the thing you expect, not for time.
- **E2E flakiness often comes from shared state.** Seed a fresh clinic per run.

## Interview talking points

- "The daily report is one grouped query projected to a DTO; I checked the generated SQL and execution
  plan, and cached past days because they're immutable."
- "My end-to-end test opens two browser contexts, a patient and a staff member, and asserts the patient's
  page changes when staff call next, so it covers the API, the database, SignalR and React together, in CI."

## Self-quiz

1. How do you see the SQL EF Core generates for a query?
2. Why must "hour of day" be computed in the clinic's time zone?
3. Why cache past days but not today?
4. What makes Playwright's `expect` better than sleeping?
5. Why only one or two end-to-end tests?

<details><summary>Answers</summary>

1. Logging (`LogTo` or the `Microsoft.EntityFrameworkCore.Database.Command` category) or `ToQueryString()`.
2. Staff think in local hours; UTC would shift the busy morning into the previous evening's hours.
3. Past days are closed and immutable; today changes every few minutes.
4. It retries until the condition holds or times out, so it's fast when things are fast and tolerant when slow.
5. They're slow and more fragile; most behaviour is covered faster by unit and integration tests. E2E proves the pieces connect.

</details>
