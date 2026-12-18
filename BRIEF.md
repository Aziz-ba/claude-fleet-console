# Brief: Fleet Console — a starter kit for multi-session Claude Code setups

## Problem
Anyone running several Claude Code sessions at once (one per project, or a hub
coordinating workers) hits the same two gaps:
1. **No shared status view.** Each session's state lives in its own transcript;
   there's no single place to see what every session is doing or what's blocked.
2. **No governance pattern.** Nothing stops a worker session from spawning its own
   sub-sessions unchecked, approving a risky action on the user's behalf, or
   drifting without a record of who decided what.

Claude Code itself ships no answer to either gap. People improvise one-off
scripts or just tolerate the blind spot.

## Audience
Developers and power users running 3+ parallel Claude Code sessions (a "hub +
workers" setup, or just several unrelated project sessions) who want a cheap way
to see fleet-wide status and keep one consistent set of safety rules across all
of them, without building tooling from scratch.

## Solution: package a pattern that's already working, not a new product
This isn't a new idea — it's extracting a governance + dashboard pattern already
in daily use (see [docs/governance.md](docs/governance.md)) into a reusable,
generic starter kit. Strip anything personal (project names, paths, data); keep
the structure.

## 3 concrete features
1. **"Fleet Status" dashboard template** — a single-file HTML Claude artifact
   (dark theme, no build step) that lists sessions with a status badge
   (active / idle / blocked) and a "waiting on you" section with tap-to-answer
   buttons that send the user's choice straight back to Claude via the artifact
   comment API — no retyping the decision in chat.
2. **CLAUDE.md templates** — a hub-level template (coordinates workers, relays
   their blocking questions, maintains the dashboard) and a worker-level
   template (reports status, flags decisions, never spawns its own
   sub-sessions) encoding the governance rules below as copy-paste starting
   points.
3. **Governance model doc** — the rules that make delegation safe: hub-relay
   authority (workers escalate through the hub, not directly to the user),
   autonomy on routine/reversible technical choices, a fixed hard-stop list
   (deletions, payments, sending messages, account/credential actions,
   physical-world actions) that always needs the user's explicit one-time yes,
   and a ban on workers spawning their own child sessions.

## Tech / format
- Plain static files: Markdown templates + one self-contained HTML file (the
  dashboard). No backend, no build step, no dependencies.
- Ships as a public GitHub repo so it's forkable/cloneable.
- The dashboard is also published as a Claude artifact (shareable link) so
  people can see a live example before copying the template.
