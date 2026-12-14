# Module 9 — One stretch feature, rate limiting, audit log

**Week 9 · about 8 hours**
**Done when:** your chosen stretch feature is merged with tests, the join endpoint is rate limited, and
staff actions are audited.

## Why employers care

Rate limiting, auditing and multi-tenancy are "production thinking". Ads mention security and API
hardening; being able to say how you stopped someone spamming fake tickets, and how you can tell who
marked a patient as no-show, is concrete evidence.

## Learning goals

- Use ASP.NET Core's built-in rate limiter with per-IP partitions, correctly behind a proxy.
- Build an audit log with an EF Core `SaveChanges` interceptor (or explicitly in the service) and choose between them.
- Implement one stretch feature end to end with tests.
- Run a security review of your own code.

## Pick ONE stretch feature (decide in session A)

| Option | What it teaches | Effort |
|---|---|---|
| **A. Several clinics in one app** (multi-tenancy) | EF Core global query filters (EF Core 10 supports named filters), tenant from the JWT claim, cross-tenant tests | Medium; strongest for interviews |
| **B. Booked appointments between walk-ins** | Domain design: an ordering policy (e.g. an appointment due within 10 minutes takes the next call), more concurrency cases | Medium-high |
| **C. Bahasa Melayu / English switch** | i18n in React (`react-i18next`), localised API errors | Low; nice for local demos |

Recommendation: **A**, because "each clinic sees only its own data" is a question interviewers love, and
you already pass `clinic_id` everywhere.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| Rate limiting middleware | Fixed window, sliding window, token bucket; `PartitionedRateLimiter`; 429 + `Retry-After` | "Rate limiting middleware in ASP.NET Core" |
| Forwarded headers | The real client IP is in `X-Forwarded-For` behind App Service | "Configure ASP.NET Core to work with proxy servers" |
| Interceptors | `SaveChangesInterceptor` sees entity changes before they're saved | "EF Core interceptors" |
| Global query filters | A `WHERE` EF adds to every query for an entity; `IgnoreQueryFilters` | "EF Core global query filters" |

## Paste into Claude Code

```text
We're starting Giliran Module 9 (week 9): rate limiting, audit log, and one stretch feature. Read CLAUDE.md and docs/modules/module-09-stretch-and-hardening.md.

Be my mentor:
- Help me pick the stretch feature by asking what kinds of jobs I'm applying to, then recommend one.
- I write: the rate-limit policy and its partition key, the audit log design, and the core of the stretch feature (for multi-tenancy: the query filter and the cross-tenant tests). Hints in levels.
- Make me prove the rate limit uses the real client IP behind App Service's proxy, not the proxy's IP.
- At the end, run a security review of the whole API with me (auth on every endpoint, input validation, CORS, secrets, logging of personal data, headers) and turn findings into issues.
```

## How Claude should run this module

- Session A: choose the feature; tasks 1–2 (rate limit, audit). Session B and C: task 3 (stretch feature),
  task 4 (security pass).

## Tasks

### 1. Rate limit the join endpoint [YOU WRITE]

- Policy for `POST /join`: e.g. 5 joins per IP per 10 minutes (choose and justify), 429 with `Retry-After`.
- Partition by client IP after forwarded headers are processed. Test: from the same IP, the 6th join gets 429; another IP is unaffected.
- A gentle global limit for authenticated endpoints, partitioned by user id.
- Think: a whole clinic's patients may share one Wi-Fi IP. Does your limit block a busy morning? Adjust.

### 2. Audit log [YOU WRITE]

- `AuditEntry`: who (user id, role), what (action), which ticket, from/to status, when, and the request's correlation id.
- Choose: a `SaveChangesInterceptor` that records status changes automatically, or explicit calls in
  `QueueService`. Discuss with Claude: automatic catches everything but knows less about intent; explicit
  is clearer but easy to forget.
- Admin page: today's actions, filterable by staff member.
- Don't put patient phone numbers in the audit log.

### 3. The stretch feature [YOU WRITE]

**If A (multi-clinic):**
- A global query filter on every clinic-owned entity using the current user's `clinic_id`.
- Anonymous endpoints (join, ticket page) resolve the clinic from the slug or the ticket, not from a claim.
- Background jobs process all clinics: they need `IgnoreQueryFilters()` deliberately. Ask Claude how to avoid forgetting.
- Tests: staff from clinic B can't see, call, or modify clinic A's tickets through any endpoint or SignalR group.
- Seed a second demo clinic.

**If B (appointments):** write the ordering policy as a pure function with many unit tests first, then wire it into call-next. Re-run Module 3's parallel tests.

**If C (i18n):** extract all strings, add `ms` and `en`, a language toggle remembered per device, and translate API error messages with `Accept-Language`.

### 4. Security pass [YOU RUN with Claude]

Run Claude Code's `/security-review` and go through, at least:
- Every endpoint has the right policy (list them all; anonymous ones are deliberate).
- Input validation and max lengths on every DTO.
- CORS allows only your origins.
- No personal data (phone numbers) or tokens in logs or Application Insights.
- Security headers on the web app (CSP, `X-Content-Type-Options`, frame options) via `staticwebapp.config.json`.
- Dependency check: `dotnet list package --vulnerable` and `npm audit`.

Create issues for anything not fixed this week.

## Acceptance checks

- [ ] Join is rate limited per real client IP; tests cover the limit.
- [ ] Every status change is in the audit log with who and when.
- [ ] Stretch feature merged with tests (for A: cross-tenant tests for HTTP and SignalR).
- [ ] Security review done; findings fixed or filed as issues.

## Senior engineer gotchas

- **Rate limiting by IP behind a proxy without forwarded headers limits everyone at once.**
- **Query filters are easy to bypass by accident** with raw SQL, and easy to forget in jobs. Test the boundaries.
- **Audit logs are append-only.** No update or delete endpoints for them.

## Interview talking points

- "Join is rate limited per client IP, with forwarded headers configured so it sees the real IP behind
  App Service; I tuned it so a whole clinic on shared Wi-Fi isn't blocked."
- "Each clinic only sees its own data through an EF Core global query filter driven by the JWT's clinic
  claim, and I have tests that try to cross the boundary over HTTP and SignalR."
- "Every staff action is audited: who changed which ticket from what to what, and when."

## Self-quiz

1. What partition key did you use for the join rate limit, and what's its weakness?
2. What do forwarded headers do, and what breaks without them on App Service?
3. Interceptor vs explicit audit calls: which did you choose and why?
4. How does a background job read across all clinics when a global query filter is on?
5. Name three things you checked in your security review.

<details><summary>Answers</summary>

1. Client IP. Many patients may share one IP (clinic Wi-Fi, mobile carrier NAT); an attacker can rotate IPs.
2. They make the app use the original client IP and scheme from proxy headers. Without them, every
   request seems to come from the proxy (rate limiting breaks) and HTTPS detection is wrong.
3. Any well-argued answer: automatic coverage vs explicit intent.
4. `IgnoreQueryFilters()` deliberately, in a clearly named place, with tests.
5. For example: endpoint authorization, input validation, CORS, logged personal data, secrets, security headers, vulnerable packages.

</details>
