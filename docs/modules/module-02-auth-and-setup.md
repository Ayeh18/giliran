# Module 2 — Identity, JWT, roles, clinic setup, integration tests

**Week 2 · about 8 hours**
**Done when:** an admin can log in and create rooms and staff from the API docs page, and integration
tests run against a real SQL Server in a container.

## Why employers care

"Auth and API security" is in almost every .NET ad. Being able to explain how a JWT is issued, signed,
validated, and refreshed, and how role policies protect endpoints, is a common interview topic. Testing
against a real database with Testcontainers signals that you test seriously.

## Learning goals

- Explain authentication vs authorization, and claims, roles, and policies in ASP.NET Core.
- Issue a signed JWT access token and validate it with the JwtBearer handler.
- Implement rotating refresh tokens stored as hashes, with reuse detection.
- Protect endpoints with role-based policies (Admin, Staff, Doctor) and scope data to the user's clinic.
- Write integration tests with `WebApplicationFactory` and Testcontainers.

## Concepts to understand first

| Concept | What to know | Search for |
|---|---|---|
| ASP.NET Core Identity | User store, password hashing, roles; you use `UserManager`, `SignInManager`/`CheckPasswordAsync` | "Introduction to Identity on ASP.NET Core" |
| JWT structure | header.payload.signature; signed not encrypted; claims; `exp`, `iss`, `aud` | "JwtBearer authentication", jwt.io |
| Access vs refresh token | Short-lived (≈15 min) access token; long-lived refresh token kept server-side, rotated on use | "refresh token rotation" |
| Policies | `AddAuthorization(o => o.AddPolicy(...))`, `RequireRole`, `[Authorize(Policy=...)]` / `.RequireAuthorization()` | "policy-based authorization" |
| Middleware order | `UseAuthentication` before `UseAuthorization` | "ASP.NET Core middleware order" |
| `MapIdentityApi` | Built-in endpoints since .NET 8 that issue *opaque bearer tokens*, not JWTs | "Use Identity to secure a Web API backend" |
| Testcontainers | Starts a real Docker container per test run; `IAsyncLifetime` fixtures | "Testcontainers for .NET MsSql" |
| Laravel mapping | Sanctum/Passport ≈ JWT bearer; Gates/Policies ≈ authorization policies; middleware ≈ middleware | — |

## Paste into Claude Code

```text
We're starting Giliran Module 2 (week 2): Identity, JWT with refresh tokens, role policies, clinic setup endpoints, and integration tests with Testcontainers. Read CLAUDE.md and docs/modules/module-02-auth-and-setup.md.

Be my mentor:
- Start by drawing (in text) the full login → API call → token expiry → refresh → logout flow, and ask me to explain each arrow back before we code.
- Explain why we write our own JWT issuing instead of MapIdentityApi, and let me write an ADR about it.
- I write the token service and refresh-token rotation. Give me hints in levels; review my code with a security eye (signing key handling, expiry, clock skew, hashing, reuse detection).
- Scaffold the Identity wiring, the Testcontainers fixture, and the setup endpoints' DTOs.
- Every protected endpoint needs a test for 401 (no token), 403 (wrong role), and success.
```

## How Claude should run this module

- Session A: tasks 1–3 (Identity + login). Session B: tasks 4–5 (refresh + policies). Session C: tasks 6–7 (setup endpoints + tests).
- Spend time on the security review. Ask Zarif "what happens if an attacker steals X" for the access
  token, the refresh token, and the signing key.
- Make sure the integration-test fixture is fast (one container per test collection, not per test).

## Tasks

### 1. Add Identity [CLAUDE MAY SCAFFOLD]

- `ApplicationUser : IdentityUser<Guid>` in Infrastructure with `ClinicId` and `DisplayName`.
- `GiliranDbContext` inherits `IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>`.
- `AddIdentityCore<ApplicationUser>()` + roles + EF stores. Password rules that are sensible, not silly.
- Migration. Read it: which tables did Identity add?
- Seed roles (Admin, Staff, Doctor) and one demo admin in Development.

### 2. Decide: custom JWT or `MapIdentityApi`? [YOU WRITE the ADR]

Write `docs/decisions/0001-jwt-with-refresh-tokens.md` (half a page): options, choice, consequences.
Points to weigh: `MapIdentityApi` issues opaque tokens, not JWTs; you need role claims and a clinic claim;
the SignalR connection needs the token too; your plan and job ads say JWT.

### 3. Token service and login [YOU WRITE]

- `ITokenService` (interface in Application, implementation in Infrastructure) that creates an access
  token with claims: `sub`, `email`, roles, `clinic_id`, plus `iss`, `aud`, `exp` (15 minutes).
- Signing key from configuration (user-secrets locally), at least 256 bits, HMAC-SHA256.
- `POST /auth/login`: check the password, return `{ accessToken, refreshToken, expiresAt }`.
  Return the same error for "no such user" and "wrong password". Ask yourself why.
- Configure `AddAuthentication().AddJwtBearer(...)` with `TokenValidationParameters`: validate issuer,
  audience, lifetime, signing key; a small `ClockSkew`.

**Check:** decode your token on jwt.io. Change one character of the payload and call the API: you get 401.

### 4. Refresh tokens with rotation [YOU WRITE]

- `RefreshToken` entity: `UserId`, `TokenHash` (SHA-256 of a random 32+ byte value), `ExpiresAt`,
  `CreatedAt`, `RevokedAt`, `ReplacedByTokenHash`, `FamilyId`.
- `POST /auth/refresh`: find by hash, check not expired/revoked, revoke it, issue a new pair.
- **Reuse detection:** if a token that was already rotated is used again, revoke the whole family
  (someone stole it). Write the test for this before the code.
- `POST /auth/logout`: revoke the current refresh token.

Question to answer: why store the hash and not the token itself?

### 5. Role policies and clinic scoping [YOU WRITE]

- Policies: `AdminOnly`, `StaffOrAdmin`, `DoctorOrStaff` (decide what each endpoint needs).
- A small `ICurrentUser` service that reads `clinic_id` and the user id from `HttpContext.User`.
- Every query for clinic data filters by the current user's clinic. (Module 9 may turn this into an EF
  Core global query filter; for now do it explicitly so you see it.)

### 6. Clinic setup endpoints [split]

- [CLAUDE MAY SCAFFOLD] DTOs and validation (`[Required]`, `[MaxLength]`, or FluentValidation if you prefer).
- [YOU WRITE] Endpoints for Admin: rooms (create, list, rename, deactivate), doctors (create, list,
  assign default room), staff accounts (create with role, list, disable), opening hours.
- Use `TypedResults` / `Results<Ok<T>, NotFound, ValidationProblem>` so the OpenAPI document is accurate.
- Add the JWT security scheme to the OpenAPI document so you can click "Authorize" in Scalar/Swagger.

### 7. Integration tests with Testcontainers [CLAUDE MAY SCAFFOLD the fixture, YOU WRITE the tests]

- Fixture: start `MsSqlContainer` once per collection; a `WebApplicationFactory<Program>` subclass that
  swaps the connection string and applies migrations.
- A helper to log in as a seeded admin/staff/doctor and get an authenticated `HttpClient`.
- Reset data between tests (Respawn is a popular choice — ask Claude to compare with recreating the DB).
- Tests for each setup endpoint: 401 without token, 403 with the wrong role, success with the right one,
  and "admin of clinic A cannot see clinic B's rooms".
- Add the integration tests to CI (GitHub-hosted Ubuntu runners have Docker).

## Acceptance checks

- [ ] In the API docs page, you log in as admin, click Authorize, and create a room and a staff user.
- [ ] Access token expires in 15 minutes; refresh returns a new pair; the old refresh token no longer works.
- [ ] Reusing a rotated refresh token revokes the family (test proves it).
- [ ] Every setup endpoint has 401/403/200 tests; a cross-clinic access test exists.
- [ ] Integration tests run in CI against a real SQL Server container.
- [ ] ADR 0001 is committed.

## Senior engineer gotchas

- **JWTs are signed, not encrypted.** Anyone can read the payload. Never put the phone number or
  anything private in it.
- **You can't revoke an access token** before it expires (without extra machinery). That's why it's short-lived.
- **Where the React app keeps tokens** is a real trade-off: memory + refresh token in an `HttpOnly`,
  `Secure`, `SameSite` cookie is safer against XSS than `localStorage`. Discuss with Claude and decide;
  record it in the ADR. Cross-site cookies between Static Web Apps and App Service domains need care in Module 6.
- **The default JWT handler maps claim names** (e.g. `sub` to a long URI). Know how to turn mapping off
  or read the right claim type, or your `ICurrentUser` will return null.
- **Testcontainers needs Docker.** Make the fixture fail with a clear message if Docker isn't running.

## Interview talking points

- "Access tokens are 15-minute JWTs with role and clinic claims; refresh tokens are random values stored
  hashed, rotated on every use, and if a rotated one is replayed I revoke the whole token family."
- "I chose custom JWT over `MapIdentityApi` because I needed role and clinic claims and the same token
  for SignalR; the trade-off is more code I have to test, which I did."
- "Integration tests use Testcontainers so they hit a real SQL Server, the same engine as production."

## Self-quiz

1. What's the difference between authentication and authorization? Which middleware does each?
2. What three things must the API validate on every JWT besides the signature?
3. Why rotate refresh tokens, and what does reuse detection protect against?
4. Why return the same error for an unknown email and a wrong password?
5. Why is an in-memory database a poor choice for these integration tests?

<details><summary>Answers</summary>

1. Authentication is who you are (`UseAuthentication` builds `HttpContext.User` from the token);
   authorization is what you may do (`UseAuthorization` checks policies/roles).
2. Issuer, audience, and lifetime (expiry), with a small clock skew.
3. A stolen refresh token becomes useless after the legitimate client uses it once; if the thief uses it
   first, the legitimate client's next refresh is a reuse, so the family is revoked and both are logged out.
4. To avoid user enumeration: an attacker shouldn't learn which emails have accounts.
5. It doesn't behave like SQL Server: no real transactions/locking, different query translation, no row
   versions. Bugs (especially concurrency) would pass tests and fail in production.

</details>
