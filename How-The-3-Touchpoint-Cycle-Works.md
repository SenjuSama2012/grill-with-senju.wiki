# How the 3-Touchpoint Cycle Works

Most AI coding sessions fail for one simple reason: the AI starts writing code while the plan is still fuzzy, then spends ten rounds undoing its own assumptions.

**Grill with Senju** prevents that by separating **deciding** from **building** into three clean human touchpoints.

---

## Touchpoint 1 — Front-End Design *("The Elephant")*

You and your AI agent remember everything about the conversation ("the Elephant").

- **Single-session feature:** Run `grill-with-docs` (which combines `grilling`, `domain-modeling`, and the local Card UI `grill-with-ui`).
- **Multi-session project:** Run `wayfinder` first to map decision tickets on Forgejo, GitHub, or local markdown, then settle them one at a time.
- **Chat + Card UI parity:** Every question, lettered option, and recommendation appears in both the chat transcript and the local browser Card UI.
- **Outputs:**
  - Settled terms land immediately in `GLOSSARY.md`.
  - Hard-to-reverse architectural trade-offs land in `docs/adr/`.
  - One concrete, buildable spec is written to disk. **Zero product code is written yet.**

---

## Touchpoint 2 — The Goldfish Gate *(Max 2 Rounds)*

Once the spec is written, run `goldfish` on it.

Why "Goldfish"? Because the reviewers have **zero memory** of your design chat. If something only made sense in your head or earlier chat messages, they will catch it immediately.

- Spawns **3 isolated, read-only subagents** in parallel:
  1. **Naive** — reads as a brand-new engineer trying to implement the spec literally.
  2. **Skeptic** — hunts for contradictions, missing edge cases, and unstated assumptions.
  3. **Hostile** — runs a 7-point security, privacy, and abuse audit (`security-standards`).
- **Token-capped to 2 rounds max:**
  - **Clean Round 1** (0 valid Blockers/Majors) → exits immediately!
  - **Round 2** → auto-fixes unambiguous defects, batches only genuine human decisions (`Hand back`) for you, and auto-files any remaining non-blocking Majors as `goldfish-followup` issues instead of looping forever.

---

## Autonomous Build Engine *(Hands-Off)*

Once Goldfish passes, `grill-with-senju` runs autonomously:

1. **`to-tickets`** — Breaks the spec into tracer-bullet tickets with explicit blocking edges.
2. **`implement-spec` + `tdd`** — Builds unblocked slices test-first, enforcing language & security floors (`rust-best-practices`, `typescript-best-practices`, `react-best-practices`, `ui-ux-standards`, `security-standards`).
3. **Single-pass `code-review`** — Runs two parallel reviewers (*Standards* + *Spec Drift*). Fixes only hard violations in one pass and files non-blocking leftovers as `review-followup` issues (zero infinite churn loops).
4. **`commit-push-pr` + `pr`** — Runs `scripts/pre-push-leak-check.mjs`, stamps `Co-Authored-By:`, pushes explicitly to Forgejo or GitHub, and opens a structured PR with Summary, Evidence, Merge Danger, and `## Follow-Up Issues`.

---

## Touchpoint 3 — Final Review *(You)*

Open the pull request on Forgejo or GitHub, read the Summary, Evidence, Merge Danger, and any filed follow-up issue links, and merge.
