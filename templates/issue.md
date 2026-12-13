<!--
Template: 01_raw/issues/<slug>.md
Language: prose in the project language (.claude/project/project.json → language); identifiers English.

⚠️ If the issue has a tracker ticket, **don't write this file by hand** — run `/readissue <url>`, which
   mirrors the description + every comment + attachments into 01_raw/issues/issue_<n>.md.
   This template is for work with **no ticket**: an in-session request, a bug found here, a change request.

New file: copy to 01_raw/issues/<slug>.md and delete this comment block.
Slug: short English kebab-case naming the symptom, not the fix.

Rules:
- `status:` has exactly three values — `open` / `shipped (…)` / `abandoned (…)` (vault CLAUDE.md §Issue
  status vocabulary). Never `closed` / `resolved`, never blank — `/pending` can't see a file without it.
- `state:` belongs to the tracker (written by /readissue), not to us — a ticket-less file has none.
- Append-only once opened: never edit the original block; add updates below the bottom divider under a
  dated heading.
- Evidence must come from a real Grep/Read — never guess a path or line number. Line offsets quoted from a
  `referenceRepos` checkout won't match the primary repo; grep the symbol and write the line you see.
- Code links are `../../../<repo>/<path>`. When the workspace root is itself the repo (`"repos": ["."]`),
  drop the `<repo>/` segment (`../../../<path>`) and write `area:` as the project name.
- If unsure of severity / area, ask the user.
- Proposed fix only when the user already has a direction; otherwise leave it for architect.
-->
---
name: <slug-with-hyphens>
type: issue
opened: YYYY-MM-DD
status: open
severity: high|medium|low (<short reason — correctness / data-integrity / security / performance / clarity>)
area: <repo name from project.json repos> | vault
git-ref: <ticket URL if any; otherwise <repo>@<branch> short-sha of the code you read>
---

# <Title — action-oriented, short>

## YYYY-MM-DD — Issue opened

### Problem
<1–2 paragraphs: what is broken and why it matters.>

### Evidence
<Real code references with file:line + relative links. Read/Grep before writing.>

- [`../../../<repo>/<path>`](../../../<repo>/<path>) — `<symbol>()` (~line NN): <what you saw>

```
<short load-bearing snippet only>
```

### Impact
<One concrete case: who / what happens / real consequence. A table for several cases.>

| Case | Today | Expected |
|---|---|---|
| ... | ... | ... |

### Proposed fix
<optional — only when the user already has a direction>

### Related
- Wiki: [`../../03_wiki/<folder>/<note>.md`](../../03_wiki/<folder>/<note>.md)

### Open questions
1. <question — or "None.">

---

<!-- Append future updates below this line. Don't rewrite the entry above. -->
