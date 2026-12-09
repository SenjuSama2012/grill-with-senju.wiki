# Forgejo & GitHub Setup

**Grill with Senju** supports both self-hosted **Forgejo** and **GitHub** seamlessly — with zero hardcoded IPs and fail-closed leak protection.

---

## 1. Self-Hosted Forgejo Host Resolution

Skills never hardcode private IPs or homelab domains. Forgejo host resolution checks in this order:

1. `$FORGEJO_URL` environment variable
2. `~/.config/forgejo/host`
3. Explicit host line in `docs/agents/issue-tracker.md`
4. Origin extracted from `git remote get-url forgejo`

API authentication reads `~/.config/forgejo/token` (or `tea` CLI).

---

## 2. Fail-Closed Pre-Push Leak Gate

Wire `scripts/pre-push-leak-check.mjs` into `.git/hooks/pre-push` so accidental private LAN IPs, `.env` files, personal emails, or tokens are blocked before any push leaves your machine:

```sh
printf '%s\n' '#!/usr/bin/env bash' 'set -euo pipefail' 'exec node scripts/pre-push-leak-check.mjs' > .git/hooks/pre-push
chmod +x .git/hooks/pre-push
```

To scan an entire repository and verify your git author identity:

```sh
node scripts/pre-push-leak-check.mjs --full-tree --check-identity
```

---

## 3. Mandatory AI Co-Author Attribution

Every AI-assisted commit includes a `Co-Authored-By:` trailer after a blank line at the end of the commit message so Forgejo and GitHub credit AI contributors accurately:

```text
feat: add feature summary

Co-Authored-By: Grok <noreply@x.ai>
Co-Authored-By: Gemini <noreply@google.com>
Co-Authored-By: Claude <noreply@anthropic.com>
```

---

## 4. Publishing to Public GitHub (Two Patterns)

- **1-to-1 Forgejo → GitHub Push Mirror (Best for open-source / learning repos):**
  Start from a clean-slate repo with your public GitHub noreply email (`<id>+<user>@users.noreply.github.com`), install the `.git/hooks/pre-push` leak guard, push to Forgejo, and enable **Forgejo → Settings → Mirror Settings → Push Mirror** (`sync_on_commit: true`).
- **Two-Clone Snapshot Model (Best for private-first / commercial repos):**
  Follow `skills/public-release/SKILL.md` to export sanitized `HEAD` snapshots via `git archive` into a separate public GitHub clone so private commit history never touches GitHub.
