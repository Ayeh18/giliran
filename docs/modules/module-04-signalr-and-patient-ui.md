# Module 4 — SignalR hub, React app, join and live ticket pages

**Week 4 · about 8 hours**
**Done when:** two browser windows update each other within a second: a patient's ticket page
changes the moment staff call next in another window.

## Why employers care

Real-time features are increasingly common (dashboards, notifications, chat, tracking). SignalR is
the .NET answer, and designing *who receives what* (groups, auth, privacy) is the part that shows
judgement. On the React side, wiring push events into TanStack Query's cache cleanly is a skill
React + .NET teams want.

## Learning goals

- Explain how SignalR works: hubs, connections, transports (WebSockets first, fallbacks), negotiate.
- Design groups for a multi-audience app and keep private data out of public groups.
- Authenticate hub connections (JWT for staff, ticket token for patients).
- Push from application code through `IHubContext`, after the save succeeds, behind an interface.
- Build a Vite + React + TypeScript app with React Router and TanStack Query.
- Merge real-time events into the query cache, and recover correctly after a reconnect.
- Compute position and estimated wait as a pure, unit-tested function.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Hub | Server class clients connect to; methods clients call; `Clients.Group(...)` to push | "Overview of ASP.NET Core SignalR" |
| Strongly typed hub | `Hub<IQueueClient>` so pushes are compile-checked | "strongly typed hubs" |
| Groups | Named sets of connections; membership is per *connection* and is lost when it reconnects | "Manage users and groups in SignalR" |
| `IHubContext<T>` | Push from outside the hub (services, background jobs) | "Send messages from outside a hub" |
| Hub auth | Browsers can't set headers on WebSockets; the token goes in the `access_token` query string | "Authentication and authorization in ASP.NET Core SignalR" |
| JS client | `@microsoft/signalr`, `HubConnectionBuilder`, `withAutomaticReconnect`, `onreconnected` | "ASP.NET Core SignalR JavaScript client" |
| TanStack Query | Server state cache; `useQuery`, `setQueryData`, `invalidateQueries` | TanStack Query docs |
| Laravel mapping | Laravel Echo/Reverb broadcasting with private/presence channels ≈ SignalR groups with auth | — |

## Paste into Claude Code

```text
We're starting Giliran Module 4 (week 4): SignalR hub and groups, the React app, and the patient join and live ticket pages. Read CLAUDE.md and docs/modules/module-04-signalr-and-patient-ui.md.

Be my mentor:
- First, have me design the SignalR groups and the messages each audience receives (staff, doctor, TV, one patient) in a table. Challenge it on privacy (no names or phone numbers on public screens) and on message volume (Azure SignalR free tier counts messages).
- I write: the hub and its group-joining rules, the IQueueNotifier interface and where it's called, the position/estimated-wait function and its tests, and the React hook that connects SignalR events to TanStack Query.
- You may scaffold: the Vite project, routing, API client, forms and styling.
- Make me prove reconnect works: stop the API, start it again, and the ticket page must recover without a manual refresh.
```

## How Claude should run this module

- Session A: tasks 1–3 (design + hub + notifier). Session B: tasks 4–6 (estimate, React setup, join page).
  Session C: tasks 7–8 (live ticket page, reconnect, hub test).
- Keep asking "who can see this?" for every message.

## Tasks

### 1. Design groups and messages [YOU WRITE, in `docs/decisions/0003-signalr-groups.md`]

A starting point to challenge, not copy:

| Group | Who joins | How they're allowed in | Receives |
|---|---|---|---|
| `clinic:{id}:staff` | Staff, doctors, admin | JWT with matching `clinic_id` claim | full queue changes (names visible) |
| `clinic:{id}:public` | TV displays, patient pages | TV display token, or a valid ticket token | now-serving + waiting *numbers* only, no names |
| `ticket:{id}` | One patient's page | valid ticket token for that ticket | "it's your turn, Room 2", status changes |

Questions to settle:
- Should each patient receive their own position message on every change (N messages per change),
  or should one public message carry the ordered list of waiting numbers so each page computes its
  own position (1 message per change)? Consider the free tier's daily message limit (check how Azure
  SignalR counts messages).
- Who decides group membership: the client calling `JoinGroup("anything")` (never), or the server
  based on claims and validated tokens (always)?

### 2. The hub [YOU WRITE]

- `QueueHub : Hub<IQueueClient>` mapped at `/hubs/queue`.
- `OnConnectedAsync`: if the user is authenticated staff, add to the staff group for their clinic.
- `WatchTicket(ticketId, token)`: verify the token hash, then add to `ticket:{id}` and the clinic's
  public group. Wrong token → throw a `HubException` and add nothing.
- `WatchDisplay(clinicSlug, displayToken)`: same idea for the TV.
- JwtBearer: read `access_token` from the query string for requests to `/hubs/queue`
  (`JwtBearerEvents.OnMessageReceived`). Ask Claude why only for that path.

### 3. Push after save, behind an interface [YOU WRITE]

- `IQueueNotifier` in Application (`TicketCalledAsync`, `QueueChangedAsync`, ...). Implementation in Api
  using `IHubContext<QueueHub, IQueueClient>`. Application never references SignalR. Why?
- Call it from `QueueService` **only after** `SaveChangesAsync` succeeds. Check your call-next retry loop
  from Module 3: is the notification outside the loop?
- In tests, replace it with a fake that records calls, and assert that a call-next sends exactly one
  "ticket called" notification even when the save was retried.

### 4. Position and estimated wait [YOU WRITE, test first]

A pure function in Application or Domain, unit-tested:

- Position = number of `Waiting` tickets today with a lower number than mine, plus one.
- Average consultation time = average (`CompletedAt - CalledAt`) of the last ~10 completed tickets today;
  fall back to a clinic default (say 10 minutes) when there aren't enough.
- Estimate ≈ position × average ÷ number of active rooms. Show a range ("about 15–20 min"), not a fake-precise number.
- Tests: first in line; no completed tickets yet; one room vs three; a skipped ticket ahead of me
  (does it count?).

### 5. React app setup [CLAUDE MAY SCAFFOLD]

- `web/`: Vite + React + TypeScript (strict), React Router, TanStack Query, `@microsoft/signalr`,
  ESLint, Vitest.
- Routes: `/join/:clinicSlug`, `/t/:ticketId`, `/login`, `/staff`, `/doctor`, `/admin`, `/tv/:clinicSlug`.
- A typed API client with the base URL from `import.meta.env.VITE_API_URL`.
- API CORS policy for the Vite dev origin, with `AllowCredentials` (SignalR needs it).

### 6. Join page [split]

- [CLAUDE MAY SCAFFOLD] the form, mobile-first layout, and styling.
- [YOU WRITE] validation (name required, Malaysian mobile number format), calling join, then navigating
  to the private ticket link and saving it in `localStorage` so a patient who closes the tab can return.
- An admin-only page that shows the clinic's join QR code (a small QR library is fine).

### 7. Live ticket page [YOU WRITE]

- `useQuery` loads the ticket by id + token.
- A `useQueueHub` hook: build the connection, `start()`, call `WatchTicket`, subscribe to events, and on
  each event update the cache (`setQueryData` for small precise updates, or `invalidateQueries` for
  "something changed, refetch" — decide which per event and say why).
- **Reconnect:** `withAutomaticReconnect()`; in `onreconnected`, call `WatchTicket` again (groups were lost)
  and refetch (events were missed while disconnected). Show a small "Reconnecting…" banner.
- Clean up on unmount (`stop()` in the effect cleanup). Watch out for React Strict Mode running effects
  twice in development; ask Claude why it does that and how to make the hook robust.
- The page shows: ticket code big, position, estimated wait range, and a clear "It's your turn: Room 2" state.

### 8. Hub integration test [CLAUDE MAY SCAFFOLD the client setup, YOU WRITE the assertions]

- In the integration tests, connect a .NET SignalR client (`Microsoft.AspNetCore.SignalR.Client`) to the
  test server (use the factory's handler; long polling is easiest in-process).
- Patient connection watches ticket A001; staff calls next via HTTP; assert the patient connection
  receives "called, Room X" within a timeout.
- A second test: a connection with a wrong ticket token gets a `HubException` and receives nothing.

## Acceptance checks

- [ ] Two browser windows: staff calls next, the patient page updates in under a second without refresh.
- [ ] Stopping and restarting the API: the ticket page shows "Reconnecting…" then recovers on its own.
- [ ] The TV/public group never receives a patient's name or phone (verify in the browser's WebSocket frames).
- [ ] Unit tests for the estimate function cover at least 4 cases.
- [ ] Hub integration tests pass in CI.
- [ ] ADR 0003 (groups) committed.

## Senior engineer gotchas

- **Never trust the client to pick its group.** Validate on the server.
- **Groups don't survive reconnects.** New connection, new id, no groups. Re-join in `onreconnected`.
- **Events are not a database.** A client that was offline missed messages; always refetch the truth after reconnecting.
- **The query string token is visible in server logs.** Keep access tokens short-lived and avoid logging full URLs for the hub path.
- **Don't push from inside the retry loop or a transaction.** Push after commit.
- **Scale-out:** with two API instances, a push from instance A doesn't reach clients on instance B. Azure
  SignalR Service (Module 6) or a Redis backplane solves that. Know this for interviews.

## Interview talking points

- "SignalR groups per clinic and per ticket, with membership decided on the server from JWT claims or
  a hashed ticket token, so a patient can only follow their own ticket and public screens never get names."
- "Queue changes are published through an `IQueueNotifier` interface after the database save succeeds,
  so the application layer doesn't depend on SignalR and retries never announce a patient twice."
- "On the client, SignalR events update TanStack Query's cache; on reconnect the page re-joins its groups
  and refetches, because messages sent while offline are gone."

## Self-quiz

1. What happens to a connection's group memberships when it reconnects?
2. Why does the hub read the JWT from the query string, and what's the risk?
3. Where should the SignalR push happen relative to `SaveChangesAsync`, and why?
4. `setQueryData` vs `invalidateQueries`: when would you use each?
5. Why does Application depend on `IQueueNotifier` rather than `IHubContext`?
6. With two API servers and no backplane, what breaks?

<details><summary>Answers</summary>

1. They're gone; the reconnected connection has a new id and must re-join (and should refetch state).
2. Browsers can't add an `Authorization` header to a WebSocket handshake. Query strings can end up in
   logs, so tokens must be short-lived and logging of that path should be careful.
3. After it succeeds. Pushing first could announce a change that then fails or is retried.
4. `setQueryData` when the event carries exactly the new data; `invalidateQueries` when the event just
   says "something changed" and a refetch is simpler and safer.
5. Dependency direction and testability: Application stays free of web concerns and tests can use a fake.
6. Clients connected to server B don't receive messages sent from server A. A backplane (Redis) or Azure
   SignalR Service fixes it.

</details>
