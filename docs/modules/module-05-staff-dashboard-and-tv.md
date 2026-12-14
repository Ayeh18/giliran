# Module 5 — Staff dashboard, doctor view, TV display, front-end tests

**Week 5 · about 8 hours**
**Done when:** a full walk-in day can be run end to end on your laptop: admin sets up, patients join,
staff call, doctors finish, the TV chimes, and nothing needs a page refresh.

## Why employers care

This is the part a non-technical interviewer sees in your demo. It also shows front-end engineering
habits that React teams look for: auth flows with token refresh, handling server conflicts in the UI,
accessibility, and component tests that test behaviour rather than implementation.

## Learning goals

- Build role-based React routes with login, in-memory access tokens, and silent refresh.
- Handle a *front-end* race: several requests getting 401 at once must trigger only one refresh.
- Design UI for server conflicts (409) and empty states.
- Build a kiosk-style TV page: large type, autoplay-safe chime, screen wake lock, accessible announcements.
- Test components with Vitest + React Testing Library, mocking the network with MSW.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Protected routes | Route guards based on auth state and role | React Router docs "auth" |
| Token refresh | Intercept 401, refresh once, replay; share one in-flight refresh promise | "single flight token refresh" |
| Mutations | `useMutation`, `isPending`, `onError`, invalidating queries after success | TanStack Query "mutations" |
| Autoplay policy | Browsers block sound until the user interacts with the page | "autoplay policy" (MDN) |
| Screen Wake Lock | Keeps a screen on while the page is visible | "Screen Wake Lock API" (MDN) |
| `aria-live` | Screen readers announce changes in live regions | "ARIA live regions" (MDN) |
| RTL philosophy | Query by role and label like a user would; avoid testing internals | Testing Library "guiding principles" |
| MSW | Mock Service Worker intercepts `fetch` in tests | MSW docs |

## Paste into Claude Code

```text
We're starting Giliran Module 5 (week 5): staff dashboard, doctor view, admin pages, the TV display, and Vitest tests. Read CLAUDE.md and docs/modules/module-05-staff-dashboard-and-tv.md.

Be my mentor:
- I write: the auth context with in-memory access token and single-flight refresh, the Call next button behaviour (pending, 409, empty queue), the TV page's chime and wake-lock logic, and the component tests.
- You may scaffold: admin CRUD pages, layout, styles, MSW setup.
- Point out the front-end race in token refresh before I write it, and ask me how to prevent two refreshes.
- At the end, run a full "walk-in day" with me using the checklist in the module and log any bug we find as a GitHub issue draft.
```

## How Claude should run this module

- Session A: tasks 1–2 (auth in React). Session B: tasks 3–5 (staff, doctor, admin).
  Session C: tasks 6–8 (TV, tests, day run).
- Ask about accessibility and mobile layout on every page review.

## Tasks

### 1. Auth context and login page [YOU WRITE]

- `AuthProvider` holding the access token **in memory** (state/ref), the user's roles and clinic.
- Login page → `POST /auth/login`. Where does the refresh token live? Follow the decision from ADR 0001.
- Protected routes: `/staff` (Staff, Admin), `/doctor` (Doctor), `/admin` (Admin). Wrong role → a clear page, not a blank screen.
- Pass the token to SignalR with `accessTokenFactory` so it always uses the *current* token.

### 2. Single-flight refresh [YOU WRITE, test first]

Scenario: the access token expires; the dashboard fires 3 requests; all get 401. A naive interceptor
refreshes 3 times; with refresh-token rotation (Module 2), the 2nd and 3rd refreshes use an
already-rotated token and trigger **reuse detection**, logging the user out. Your own security feature
bites you.

- Keep one shared `refreshPromise`; the first 401 starts it, others await the same promise, then all retry once.
- Test: three parallel calls returning 401 → exactly one refresh request (count it in MSW) → three successful retries.

This is a nice second concurrency story: the same lesson as Module 3, in the browser.

### 3. Staff dashboard [YOU WRITE the behaviour, CLAUDE MAY SCAFFOLD the layout]

- Pick a room (remember it in `localStorage`).
- **Call next** button: disabled while pending (prevents double-click double-calls from one person —
  ask yourself why the server still needs Module 3's protection anyway). Shows the called ticket clearly.
- 404/204 empty queue → friendly "No one waiting". 409 → "Someone just updated this, refreshing…" and refetch.
- Lists: Waiting (with Skip), Called (No-show, Done, Recall), Skipped/No-show (Recall).
- Live via the staff group; the list must update when another staff member acts.
- Keyboard shortcut for Call next (e.g. `N`) with a visible hint. Ask Claude about accidental presses.

### 4. Doctor view [YOU WRITE]

- Shows the patient called to *their* room and who's next in the queue.
- "Done" button. A doctor can't act on other rooms' tickets (the API enforces it; the UI just doesn't offer it).

### 5. Admin pages [CLAUDE MAY SCAFFOLD]

Rooms, doctors, staff accounts, opening hours, the join QR, and creating a TV display link.
Review the generated code with `/review` and make sure you understand the form handling.

### 6. TV display [YOU WRITE]

- `/tv/:clinicSlug?d=<displayToken>`: full screen, huge "Now serving **A012** · **Room 2**", plus the last
  3–4 called tickets. Numbers only, no names.
- **Chime:** browsers block audio until a user interaction. Show a "Tap to start" overlay once; after the
  tap, preload an `Audio` element and play it on each new call. (Optional: `speechSynthesis` to say
  "Nombor A012, Bilik 2". Ask Claude about Malay voices being available or not.)
- **Wake Lock:** request a screen wake lock and re-request it when the page becomes visible again.
- **Accessibility:** the now-serving region is `aria-live="assertive"`; high contrast; readable from 5 metres.
- Reconnect handling from Module 4, with a visible but discreet "offline" indicator.

### 7. Component tests with Vitest, RTL, MSW [YOU WRITE]

At least:
- Call next: shows pending state, then the called ticket; shows the conflict message on 409.
- Ticket page: when the hub reports a change, position updates (mock the hub hook, not SignalR internals).
- TV: plays the chime once per new call, not on re-render (mock `Audio`).
- Auth: the single-flight refresh test from task 2.
- Protected route: a Doctor visiting `/admin` sees the "not allowed" page.

Run them in CI alongside the .NET tests (`npm ci && npm test -- --run && npm run build` in `web/`).

### 8. Run a full walk-in day [YOU RUN, Claude watches]

On your laptop, with four windows (admin, staff, doctor, TV) and your phone on the same Wi-Fi as the patient:
1. Admin creates 2 rooms, 1 doctor, 1 staff, a display link.
2. Join as 6 patients (phone + browser tabs).
3. Staff calls next to Room 1 and Room 2; the TV chimes; tickets update.
4. A no-show, a skip and a recall, a done from the doctor.
5. Two staff windows press Call next at the same moment.
6. Kill the API for 10 seconds and bring it back.

Write down every bug and confusing moment as a GitHub issue. Fix the important ones this week; the rest
go to the backlog.

## Acceptance checks

- [ ] The full day run works with no manual refreshes.
- [ ] One refresh call for many simultaneous 401s (test proves it).
- [ ] Call next handles pending, empty and 409 states.
- [ ] TV chimes after "Tap to start", stays awake, and shows no patient names.
- [ ] At least 8 component tests, running in CI.
- [ ] Lighthouse accessibility score of 90+ on the ticket and TV pages.

## Senior engineer gotchas

- **Disabling the button is UX, not safety.** Two people, two browsers. The server must still be safe.
- **`localStorage` for access tokens** is readable by any injected script. Memory + refresh is the usual answer; know the trade-off.
- **Strict Mode double effects** can create two SignalR connections in development. Make your hook idempotent.
- **Don't test implementation details.** If renaming a state variable breaks a test, the test was wrong.

## Interview talking points

- "Rotating refresh tokens created a front-end race: parallel 401s would each refresh and trip my own
  reuse detection. I made refresh single-flight with a shared promise and tested it with MSW."
- "The TV page handles browser autoplay rules with a one-time tap to start, keeps the screen awake with
  the Wake Lock API, and announces calls with an ARIA live region."

## Self-quiz

1. Why can't the TV page just play a sound when the first ticket is called?
2. Three requests get 401 at once. Walk through what your interceptor does.
3. Why is disabling the Call next button not a fix for concurrency?
4. What does MSW intercept, and why is it better than mocking your API client module?
5. Where does the access token live in your React app, and what attack does that choice reduce?

<details><summary>Answers</summary>

1. Browsers block audio that wasn't started after a user gesture. One tap unlocks it for the page.
2. The first 401 starts a refresh and stores its promise; the other two await the same promise; when it
   resolves, all three retry once with the new token. If refresh fails, log out once.
3. It only stops one person double-clicking in one browser; two staff on two machines still race. Only the server can enforce it.
4. Network requests (`fetch`/XHR) at the boundary, so the real API client code is exercised and tests don't depend on its internals.
5. In memory, so a cross-site scripting bug can't simply read it from storage later; it's lost on reload,
   which the refresh token flow covers.

</details>
