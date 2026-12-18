# Fleet Console

A starter kit for anyone running several [Claude Code](https://claude.com/claude-code)
sessions at once: a **status dashboard** you can actually glance at instead of
reading N transcripts, and a small **governance model** that makes delegating
work to multiple sessions safe instead of risky.

Not a new product — this packages a pattern that's already running daily
across a real multi-session setup, stripped of anything personal, so you can
copy it into yours.

## What's in here

| Path | What it is |
|---|---|
| [`fleet-status/index.html`](fleet-status/index.html) | The dashboard template — a single-file HTML Claude artifact with a "waiting on you" section (tap-to-answer buttons) and a session list |
| [`examples/example-fleet-status.html`](examples/example-fleet-status.html) | The same template filled in with a fictional 3-session example, so you can see it before adapting it |
| [`templates/HUB-CLAUDE.md.template`](templates/HUB-CLAUDE.md.template) | `CLAUDE.md` starting point for a coordinating "hub" session |
| [`templates/WORKER-CLAUDE.md.template`](templates/WORKER-CLAUDE.md.template) | `CLAUDE.md` starting point for a worker project session |
| [`docs/governance.md`](docs/governance.md) | The four rules that make delegation safe, and why each one exists |
| [`docs/setup-guide.md`](docs/setup-guide.md) | Step-by-step adoption walkthrough |

## Why

Running one Claude Code session per project (or a hub that spins up workers)
is powerful, but two things break down fast without a pattern for them:

1. **Visibility** — with N sessions, there's no single place to see what's
   running, what's idle, and what's actually blocked on you.
2. **Safety** — without ground rules, a delegated session can spawn its own
   sub-sessions unchecked, or take an irreversible action (a delete, a send,
   a payment) without you ever being asked.

This kit is the smallest thing that fixes both: one dashboard artifact, and
four governance rules encoded directly in each session's `CLAUDE.md`.

## Quick start

1. Read [`docs/governance.md`](docs/governance.md) — four rules, five
   minutes.
2. Copy the two `CLAUDE.md` templates into your hub and worker project
   folders, filling in the placeholders.
3. Publish [`fleet-status/index.html`](fleet-status/index.html) as a Claude
   artifact (replace the example decision/session blocks with your real
   ones first).
4. Tell your hub session to keep that artifact updated as workers report in.

Full walkthrough: [`docs/setup-guide.md`](docs/setup-guide.md).

## How the dashboard actually sends your answer back to Claude

The dashboard is a plain HTML page, but published as a Claude artifact it can
call `claude.use('comments')` and `comments.sendToClaude(...)` — tapping a
button sends that button's text into the owning session's chat, exactly as
if you'd typed it. If that API isn't available (e.g. you're viewing a shared,
read-only copy), the page detects it and falls back to a plain-text
instruction instead of a broken button.

## License

MIT — see [LICENSE](LICENSE).
