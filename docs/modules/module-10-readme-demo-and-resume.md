# Module 10 — README, diagram, demo video, resume and interview prep

**Week 10 · about 8 hours**
**Done when:** someone who has never seen Giliran can try it in 2 minutes from the README, and you
can walk an interviewer through it without notes.

## Why employers care

Recruiters spend under a minute on a repo. The README decides whether anyone clicks the demo. Then an
engineer will ask you to walk through it; your learning log, ADRs and tests are your notes.

## Learning goals

- Write a README that shows a working app before any setup steps.
- Draw an architecture diagram that lives in the repo (Mermaid renders on GitHub).
- Record a 60-second demo.
- Turn the project into resume lines with real numbers.
- Rehearse the project walkthrough and the concurrency story under interview conditions.

## Paste into Claude Code

```text
We're starting Giliran Module 10 (week 10): README, architecture diagram, demo video, resume, and interview prep. Read CLAUDE.md, docs/modules/module-10-readme-demo-and-resume.md, docs/learning-log.md and everything in docs/decisions/.

Be my mentor and editor:
- Draft the README structure from the checklist in the module, but I write the "Interesting problems I solved" section myself; then edit it for clarity and brevity.
- Count my real tests (run them) and help me fill the resume lines with real figures. Never invent numbers.
- Write the Mermaid architecture diagram with me.
- Then run a 30-minute mock interview: "walk me through Giliran", deep follow-ups on Call next concurrency, SignalR, auth, and deployment, and one system design question ("how would this work for 500 clinics?"). Score me at the end.
```

## How Claude should run this module

- Session A: tasks 1–3 (README, diagram, screenshots). Session B: tasks 4–5 (video, fresh-eyes test).
  Session C: tasks 6–8 (resume, mock interviews, cleanup).

## Tasks

### 1. README [Claude drafts structure, YOU WRITE the story]

From your plan's checklist, in this order:
1. One line on what Giliran is, and the **live demo link** right under the title.
2. Demo logins table (admin, staff, doctor) and "scan this QR or open this link to join as a patient".
3. Note: first load can take 20–30 seconds because the free server and database sleep.
4. 60-second GIF/video: patient joins on a phone, staff call next, TV and phone update together.
5. 3–4 screenshots: ticket page on a phone, staff dashboard, TV display, daily report.
6. Architecture diagram with one line per part.
7. Tech stack (short list or badges).
8. **Interesting problems I solved** — [YOU WRITE]: Call next concurrency (link to the test and ADR 0002),
   SignalR groups and privacy, token refresh (server rotation + client single-flight). 3–5 sentences each.
9. CI badge and test count.
10. Run locally in one command (`docker compose up`).
11. API docs link (the OpenAPI page on the live API).
12. What I'd build next (three bullets).

### 2. Architecture diagram [together]

A Mermaid `flowchart` in the README: Phone / Staff / TV → Static Web Apps (React) → App Service (API) →
Azure SQL; API ↔ Azure SignalR ↔ clients; Application Insights; GitHub Actions → Azure. One line under it per part.

### 3. Screenshots [YOU]

Real data from the demo clinic, phone-sized for the ticket page, no personal data.

### 4. 60-second demo video [YOU]

Script it first (Claude can help): 0–10 s the problem, 10–40 s patient joins → staff calls → phone and TV
update together, 40–55 s two staff press Call next at once and each gets a different patient, 55–60 s the
stack. Make a GIF for the README and a video for LinkedIn.

### 5. Fresh-eyes test [YOU]

Give the README to a friend. Time them. Watch silently. Fix what confused them.

### 6. Resume and LinkedIn [YOU WRITE, Claude edits]

Use the lines from your plan, filling the brackets with **real** numbers (test count, update latency you
measured, run count of the parallel test). Update the headline, summary, skills, and the certificate line.
Pin the repo on GitHub; post the video on LinkedIn with a short write-up of the concurrency story.

### 7. Mock interviews [YOU, with `/quiz`]

- `/quiz 3` until you're consistently "strong" on the concurrency story.
- `/quiz 4`, `/quiz 2`, `/quiz 6`.
- The full mock interview from the paste prompt. Repeat it before real interviews.
- Prepare answers to: "What would you do differently?", "What was the hardest bug?", "How would you
  scale it to 500 clinics?" (Azure SignalR scale, read replicas or caching for public screens, durable
  queue for alerts, tenant isolation, cost), and "Why .NET after Laravel?".

### 8. Final cleanup [YOU, with `/review`]

Remove dead code and stray TODOs, make sure CI is green, add a LICENSE, tag `v1.0`, and write a short
release note. Check the live demo works one more time.

## Acceptance checks

- [ ] A stranger tries it in under 2 minutes from the README.
- [ ] README has the live link, logins, GIF, screenshots, diagram, "interesting problems", CI badge, test count.
- [ ] Resume and LinkedIn updated with real figures.
- [ ] You can tell the Call next story in under a minute without notes, and answer three follow-ups.
- [ ] `v1.0` tagged.

## Interview talking points (your full set, collected)

Re-read the "Interview talking points" section of each module and your learning log. Pick the five you
tell best and practise them out loud.

## Self-quiz (the whole project)

1. Walk through a Call next press from the button to the TV chime, naming every component.
2. What stops two staff calling the same patient, and how do you know it works?
3. How does a patient prove they can watch a ticket, without logging in?
4. What happens when an access token expires during a SignalR session?
5. What runs on every PR, and what runs on merge to main?
6. What's the weakest part of Giliran today, and what would you fix first?

<details><summary>Answers</summary>

Your own words, checked against your ADRs and learning log. If you can't answer one from memory, go back
to that module's self-quiz.

</details>
