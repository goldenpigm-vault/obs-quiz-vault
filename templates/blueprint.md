<!--
Template: 02_analysis/<YYYYMMDD>_issue_<n>.md   (no ticket → <YYYYMMDD>_<slug>.md)
Language: prose in the project language (.claude/project/project.json → language);
          identifiers / code / paths / log strings / quoted error messages / column names stay English.
          Section headings (## Goal, ## Approach, …) stay English.

Producer: the `architect` subagent (via `/analysis <issue>`). Main agent never edits a blueprint after
          architect writes it — if the plan is wrong or stale, tell the user and re-run /analysis.
Filename: YYYYMMDD = the date the blueprint was written + the slug of the issue it serves.

Rules:
- Links are always relative: code `../../<repo>/...` (02_analysis/ is two levels below the workspace
  root), wiki `../03_wiki/...`, issue `../01_raw/issues/...`. When the workspace root is itself the repo
  (`"repos": ["."]`), drop the `<repo>/` segment: `../../<path>`.
- An empty section says "None." — never delete the heading.
- No full code in a blueprint; short pseudocode for tricky logic is fine.
- "Files to modify" = certain to change; "Potentially affected" = may change depending on implementation.
- Level-1 dependency analysis only; a caller-of-caller that breaks a public contract → open question.
- ⚠️ A blueprint written **after** the code shipped declares it at the top: date written + commits already
  landed + "this records the approach taken, it is not a proposal". It must say plainly what **was** and
  **was not** run — a typecheck is not a test.
-->

# <Title — short, action-oriented>

**Source:** [../01_raw/issues/issue_<n>.md](../01_raw/issues/issue_<n>.md)
**Wiki consulted:** [../03_wiki/<folder>/<note>.md](../03_wiki/<folder>/<note>.md), ...
**Research consulted (decided):** [../01_raw/research/<slug>.md](../01_raw/research/<slug>.md) — carries `**Decided:**` pointing at …, followed. (or "None.")
**Research consulted (advisory):** [../01_raw/research/<slug>.md](../01_raw/research/<slug>.md) — not ratified; recommendation raised as OQ-x below. (or "None.")

## Goal
<2–4 sentences: the outcome, why now, what success looks like. Cite the acceptance criteria it covers.>

## Approach
<The plan in prose; each key design decision with a one-line rationale.>

## Files to modify
- [../../<repo>/<path>](../../<repo>/<path>) — <what changes / why>

## Data / cache changes
<Seed rows, config rows, message keys, DDL, cache key shapes — anything that changes *outside* the code, and
who must make the change. Or "None.">

| Table / key | Change | Who |
|---|---|---|
| ... | ... | ... |

## Potentially affected (verify before commit)
- [../../<repo>/<path>](../../<repo>/<path>) — <calls `foo()`; signature changes (a, b) → (a, b, c)>
- [../../<consumer-repo>/<path>](../../<consumer-repo>/<path>) — <reads this field> *(impact only — editing this repo is a separate task the user names)*

## Verification plan
<How each AC gets proven: what the data-only tier shows, what the live tier must seed, how many concurrent
requests and which field varies, and the negative space that must not appear in a response. Anything in
`forbiddenCalls` is never called — those paths are proven by reading and marked "not run".>

| AC | Proven by | Seed needed |
|---|---|---|
| 1 | ... | ... |

## Open questions
- <decisions needing user / spec-owner input, or things unresolvable without running code — or "None.">

## Out of scope
- <adjacent things deliberately excluded — or "None.">
