# Module 7 — Background jobs: daily close and the "you're 3 away" alert

**Week 7 · about 8 hours**
**Done when:** an alert arrives on your phone when your test ticket is 3 away, exactly once.

## Why employers care

Real systems do work outside request/response: scheduled jobs, queues, notifications. Hosted services,
`Channel<T>`, idempotency and "what if this runs twice" are everyday topics in .NET teams and good
interview material.

## Learning goals

- Write a `BackgroundService` and explain its lifetime and shutdown behaviour.
- Use `IServiceScopeFactory` to get scoped services (like `DbContext`) inside a singleton.
- Decouple work with an in-process `Channel<T>` queue.
- Make jobs idempotent and safe to run twice or on two instances.
- Send a browser push notification (Web Push with VAPID) and know its platform limits.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Hosted services | `BackgroundService.ExecuteAsync`, `stoppingToken`, registered as singletons | "Background tasks with hosted services in ASP.NET Core" |
| Captive dependency | A singleton holding a scoped service; why it's a bug | "captive dependency" |
| `PeriodicTimer` | Async-friendly timer loop | "PeriodicTimer" |
| `Channel<T>` | Thread-safe async producer/consumer queue | "System.Threading.Channels" |
| Idempotency | Running the same operation twice has the same effect as once | — |
| Web Push | Service worker + `PushManager.subscribe` + VAPID keys + a server library to send | "Push API" (MDN), "web push VAPID" |
| Laravel mapping | Scheduler + queued jobs ≈ hosted services + channels; `ShouldBeUnique` ≈ idempotency guard | — |

## Paste into Claude Code

```text
We're starting Giliran Module 7 (week 7): background jobs for the daily close and the "you're 3 away" alert. Read CLAUDE.md and docs/modules/module-07-background-jobs-and-alerts.md.

Be my mentor:
- Start by asking me what happens to a timer-based BackgroundService on our F1 App Service overnight, and make me design around it.
- I write: the daily-close logic and its idempotency, the Channel-based alert pipeline, the "who is 3 away" selection and the exactly-once guard. Hints in levels.
- You may scaffold: the service worker, the VAPID key setup, the push subscription UI.
- Make me write a test that runs the alert processing twice for the same queue change and proves only one alert is sent.
```

## How Claude should run this module

- Session A: tasks 1–2 (hosted services, daily close). Session B: tasks 3–4 (alert pipeline + exactly-once).
  Session C: tasks 5–6 (web push + testing on a real phone).
- Connect back to Module 3: the exactly-once guard is another concurrency problem.

## Tasks

### 1. Understand the "reset" you already have [discussion]

Tickets belong to a `ServiceDate`, so "today's queue" restarts every day without any job. What's left
for a job: closing the day (leftover `Waiting`/`Skipped`/`Called` tickets become `Closed`, so reports
are honest), and maybe resetting the demo clinic nightly.

### 2. Daily close [YOU WRITE]

- New status `Closed` (migration) and a domain method for it.
- `IDayCloser.CloseStaleDaysAsync(now)`: for each clinic, close tickets whose `ServiceDate` is before
  today in the clinic's time zone. Idempotent (running twice changes nothing the second time).
  Consider `ExecuteUpdateAsync` for a set-based update; ask Claude about how that interacts with row versions and the change tracker.
- A `BackgroundService` with a `PeriodicTimer` (say every 15 minutes) that creates a scope, gets the
  closer, and runs it, catching and logging exceptions so one failure doesn't kill the loop.
- **F1 sleeps when idle**, so also call the closer lazily (e.g. on first join of the day or at startup).
  Because it's idempotent, running it from several places is safe. That's the point of idempotency.
- Two instances? Idempotent set-based updates are safe to run concurrently. Ask Claude about
  `sp_getapplock` for jobs that aren't.

### 3. Alert pipeline [YOU WRITE]

- After call-next, skip, no-show or recall succeeds (after save!), `QueueService` writes a
  `QueueChanged(clinicId, serviceDate)` message to a `Channel<QueueChanged>` (bounded; decide what happens when full).
- An `AlertWorker : BackgroundService` reads the channel, creates a scope, finds tickets that are now
  at position ≤ 3, opted in to alerts, and not yet alerted.
- Patients opt in on the ticket page (task 5).

### 4. Exactly-once alerts [YOU WRITE, test first]

- `AlertSentAt` on `Ticket`. Set it and save **before** or **after** sending? Think through both failure
  cases (crash between the two) and choose: is a duplicate alert or a missed alert worse here?
- Two queue changes in quick succession can both see A015 at position 3. The row version you added in
  Module 3 makes the second `AlertSentAt` save fail. Handle it as "someone else already alerted".
- Tests (with a fake `IAlertSender`): process the same change twice → one send; process two changes in
  parallel → one send; a ticket that jumps from position 5 to 2 still gets an alert.

### 5. Browser push [split]

- [CLAUDE MAY SCAFFOLD] Service worker, VAPID key generation (keys in configuration, private key as a
  secret), "Notify me when I'm close" button that subscribes and posts the subscription to the API.
- [YOU WRITE] `WebPushAlertSender : IAlertSender` using a maintained .NET Web Push library (have Claude
  check which is current). Handle expired subscriptions (HTTP 404/410 → delete it).
- Always also send the alert over SignalR to the ticket group and show it in the page with a sound and
  `navigator.vibrate` where supported, because push isn't available everywhere.
- **iPhone:** web push on iOS only works for web apps added to the Home Screen (iOS 16.4+). Add a
  manifest and explain this on the page. Check the current rules with Claude.

### 6. Real-phone test [YOU RUN]

Deploy, join on your phone, opt in, lock the phone, call next from the laptop until you're 3 away.
The notification should arrive once. Record what happened on Android and iPhone if you can.

## Acceptance checks

- [ ] Yesterday's leftover tickets are `Closed`; running the closer twice changes nothing.
- [ ] The closer runs both on a timer and lazily; a test covers idempotency.
- [ ] Alert sent exactly once per ticket, proven by tests with repeated and parallel changes.
- [ ] Push notification arrives on a real phone; in-page alert works when push isn't available.
- [ ] No scoped services captured by singletons (ask `/review` to check specifically).

## Senior engineer gotchas

- **Never inject `DbContext` into a hosted service's constructor.** Create a scope per unit of work.
- **Unhandled exceptions in `ExecuteAsync`** stop the service (and by default, in recent .NET, the host). Catch inside the loop.
- **In-process channels lose messages on restart.** Fine here, because the worker can recompute "who's
  within 3" from the database at startup. Know when you'd need a durable queue (Azure Service Bus/Storage Queues).
- **Timers on sleeping apps don't fire.** Design for "eventually, when anything runs".

## Interview talking points

- "The daily reset is implicit: tickets belong to a service date. A hosted service closes stale days,
  and because the close is an idempotent set-based update, I also run it lazily, which matters on a
  free App Service plan that sleeps."
- "Alerts flow through a `Channel<T>` to a background worker, and an `AlertSentAt` field protected by the
  row version guarantees one alert per ticket even when two queue changes are processed at once."

## Self-quiz

1. Why can't a `BackgroundService` take `GiliranDbContext` in its constructor?
2. What does idempotent mean, and why did it let you run the closer from several places?
3. Sending first then saving `AlertSentAt`, or saving first then sending: what goes wrong in each if the app crashes in between?
4. What's lost if the app restarts with messages in the channel, and why is that OK here?
5. Why might a patient on an iPhone not get a push notification?

<details><summary>Answers</summary>

1. Hosted services are singletons; `DbContext` is scoped. Capturing it keeps one context forever (stale
   data, not thread-safe). Use `IServiceScopeFactory` per unit of work.
2. Running it twice has the same effect as once, so extra runs are harmless.
3. Send-then-save can send a duplicate after a crash; save-then-send can miss an alert. Pick based on
   which harm is worse and say why.
4. The pending "queue changed" signals. The worker can rebuild state from the database, which is the source of truth.
5. iOS supports web push only for sites added to the Home Screen (16.4+) with permission granted.

</details>
