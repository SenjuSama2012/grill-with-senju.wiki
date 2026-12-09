# Card UI Guide (`grill-with-ui`)

`grill-with-ui` is a zero-dependency local browser UI for design interviews and batched Goldfish approvals. It binds strictly to `127.0.0.1`, validates per-session CSRF tokens, stores sessions with `0700` permissions, and supports optional **OpenUI** A/B/C layout previews.

---

## Core CLI Commands

All commands work identically from this kit repo or any target project installed via `./install-senju.sh --into <dir>`:

```sh
# 1. Create a new session
node skills/grill-with-ui/server.mjs new --topic "Feature design" --intent "Settle architecture before spec"

# 2. Start the server (prints {"type":"ready","url":"http://127.0.0.1:<port>/",...})
node skills/grill-with-ui/server.mjs serve --session <session-dir> &

# 3. Publish question cards (always patch via CLI; never hand-edit state.json)
node skills/grill-with-ui/server.mjs patch --session <session-dir> <<'JSON'
{
  "agent": { "status": "waiting", "handled": 0 },
  "terms": [{ "term": "Glossary", "def": "The project's own words.", "avoid": ["context file"] }],
  "questions": [{
    "id": "q1",
    "round": 1,
    "title": "Where does a settled term land?",
    "body": "The next session should not invent the word again.",
    "level": "careful",
    "levelReason": "high stakes, close call",
    "options": [
      { "k": "A", "text": "GLOSSARY.md, the moment it settles.", "ratings": { "ux": "good", "correct": "good", "risk": "mixed", "cost": "good" } },
      { "k": "B", "text": "The chat is enough.", "ratings": { "ux": "poor", "correct": "poor", "risk": "poor", "cost": "good" } }
    ],
    "rec": { "option": "A", "why": "The glossary is the shared language. The spec is the plan." }
  }]
}
JSON

# 4. Block until the user clicks "Send to agent" (default 600s timeout; exits 124 on timeout)
node skills/grill-with-ui/server.mjs wait --session <session-dir> --timeout 600
```

---

## Managing & Resuming Sessions

| Command | Purpose |
| :--- | :--- |
| `node skills/grill-with-ui/server.mjs list` | List sessions with open question counts, pending Sends, and live URLs |
| `node skills/grill-with-ui/server.mjs url --session <dir>` | Print the live URL (verifies PID liveness) |
| `node skills/grill-with-ui/server.mjs pending --session <dir>` | Print Sends past `agent.handled` |
| `node skills/grill-with-ui/server.mjs stop --session <dir>` | Cleanly stop a running Card UI server |
| `node skills/grill-with-ui/monitor.mjs --session <dir>` | Persistent monitor wrapper forwarding NDJSON events & copying Sends to `wake.jsonl` |

---

## Session Directory & Files

Sessions live under `~/.grill-with-senju/sessions/<id>/` (override with `GRILL_HOME`; automatically falls back to `/tmp/grill-with-senju-<uid>` with `0700` permissions in read-only sandboxes).

| File | Owner |
| :--- | :--- |
| `state.json` | Agent (strictly through `server.mjs patch`) |
| `events.jsonl` | Browser page (`POST /send`), one Send per line |
| `wake.jsonl` | `monitor.mjs`, copy of each Send |
| `server.json` | `server.mjs` (`url`, `port`, `pid`) |

Run `node smoke.mjs` at any time to verify the full server, patch, CSRF, wait/timeout, OpenUI preview, and security header suite.
