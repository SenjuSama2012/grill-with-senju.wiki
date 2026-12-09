# Skills Catalog (30 Skills)

All 30 skills are symlinked into `.agents/skills`, `.claude/skills`, and `.cursor/skills` so they auto-discover across **Antigravity**, **Claude Code**, and **Cursor**.

---

## Local Grill with Senju Skills (13)

| Skill | Role |
| :--- | :--- |
| `grill-with-senju` | Master 3-touchpoint orchestrator (Design → 2-round Goldfish → Autonomous Build → Forgejo/GitHub PR). |
| `grill-with-docs` | Single-session design interview on the Card UI (`grilling` + `domain-modeling` → spec → `goldfish`). |
| `grill-with-ui` | Local browser Card UI transport with `wait`, `stop`, `list`, `patch`, `pending`, `url`, and OpenUI layout previews. |
| `goldfish` | Token-capped spec verification gate (3 isolated read-only subagents, max 2 rounds, auto-fix + follow-up filing). |
| `commit-push-pr` | Explicit Forgejo or GitHub push, PR creation, `pr` body + `## Follow-Up Issues` attachment, mandatory `Co-Authored-By:`. |
| `issue-runner` | Pull & rank open Forgejo/GitHub issues, pick one with the user, and route into Fast Track or Design Track. |
| `skill-tool` | Host helper (`node scripts/skill-tool.mjs <name>`) printing skill metadata and `SKILL.md` body. |
| `rust-best-practices` | Rust engineering floor (`unsafe` is a hard no-go). |
| `typescript-best-practices` | TypeScript floor (`any`, overriding `as`, `!`, and `@ts-ignore` are hard no-gos). |
| `react-best-practices` | React floor (state-copying effects, click-handling effects, index keys on changing lists, render-time keys are hard no-gos). |
| `ui-ux-standards` | Stack-agnostic UI/UX rubric separating hard failures from non-blocking visual polish. |
| `security-standards` | Stack-agnostic cybersecurity, privacy, AI-agent/MCP, supply-chain, and hardening rubric. |
| `public-release` | Pre-open-source sanitization, clean-history publishing, CI hardening, and leak incident response playbook. |

---

## Vendored Matt Pocock Skills (17 · v1.3.2, MIT)

| Skill | Role |
| :--- | :--- |
| `wayfinder` | Map decision tickets for multi-session efforts. |
| `grilling` | Design-tree frontier interview worded so "yes" accepts the recommendation. |
| `domain-modeling` | Captures settled terms in `GLOSSARY.md` and hard trade-offs in ADRs. |
| `grill-me` | Relentless design interview without repo files. |
| `to-spec` | Synthesize the settled conversation into one spec. |
| `to-tickets` | Break a spec into tracer-bullet tickets with blocking edges. |
| `implement` | Build one ticket test-first at agreed seams. |
| `implement-spec` | Build a full spec on one integration branch, parallelizing unblocked tickets. |
| `tdd` | Red, green, refactor — one vertical slice at a time. |
| `code-review` | Parallel two-axis review: Standards + Spec Drift. |
| `setup-matt-pocock-skills` | One-time repo setup for issue tracker (Forgejo/GitHub/GitLab/local) and domain docs. |
| `codebase-design` | Deep-module vocabulary (interface, seam, depth, adapter). |
| `diagnosing-bugs` | Tight reproduction & diagnosis loop for hard bugs and regressions. |
| `improve-codebase-architecture` | Scan a codebase for deepening opportunities and render an HTML report. |
| `pr` | Structured PR body: Summary, Evidence, Merge Danger. |
| `research` | Investigate a topic against primary sources and write findings to disk. |
| `prototype` | Throwaway HTML prototype to settle a UI or logic question. |
