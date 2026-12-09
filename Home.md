# Welcome to the Grill with Senju Wiki

**Grill with Senju** is a zero-dependency AI engineering skill pack designed to make AI coding agents **interview you first, stress-test the plan with skeptical reviewers, and build autonomously** — keeping you down to **3 clear touchpoints**.

---

## Start Here

- **[How the 3-Touchpoint Cycle Works](How-The-3-Touchpoint-Cycle-Works)** — Plain-English + technical walkthrough from raw idea to merged pull request.
- **[Card UI Guide](Card-UI-Guide)** — How the local browser interview UI (`grill-with-ui`) works, CLI commands, session files, and OpenUI layout previews.
- **[Skills Catalog](Skills-Catalog)** — What all 30 auto-discoverable skills do (13 Senju skills + 17 vendored Matt Pocock skills).
- **[Forgejo & GitHub Setup](Forgejo-and-GitHub-Setup)** — Self-hosted Forgejo config, 1-to-1 Forgejo → GitHub Push Mirrors, fail-closed leak checks, and mandatory `Co-Authored-By:` AI attribution.

---

## Quick Mental Model

| Phase | Role | Goal |
| :--- | :--- | :--- |
| **1. Design ("The Elephant")** | You + Agent | Ask hard questions up front in chat + Card UI, lock down `GLOSSARY.md` and ADRs, write one buildable spec. |
| **2. Spec Gate ("The Goldfish")** | 3 Fresh AIs *(max 2 rounds)* | `Naive`, `Skeptic`, and `Hostile` read the spec cold with zero chat history to catch missing requirements, contradictions, and security traps. |
| **3. Autonomous Build** | Agent | `to-tickets` → `implement-spec` (TDD) → single-pass `code-review` → `commit-push-pr`. |
| **4. Final Review** | You | Inspect the PR, evidence, merge danger, and any linked follow-up issues — then merge. |
