# Setup guide

A from-scratch walkthrough for adopting this pattern.

## 1. Pick your hub

If you don't already have one: create a folder that's "coordination only" —
no actual project work happens there. Copy
[`templates/HUB-CLAUDE.md.template`](../templates/HUB-CLAUDE.md.template) into
it as `CLAUDE.md` and fill in your real worker list.

If you already run several project sessions, any one folder can become the
hub — it doesn't need to be special, just consistently used as the
coordination point.

## 2. Add the governance rules to each worker

Copy [`templates/WORKER-CLAUDE.md.template`](../templates/WORKER-CLAUDE.md.template)
into each worker project's `CLAUDE.md` (or append its governance section to
an existing one). The four rules only work fleet-wide if every worker has
them, not just the hub.

## 3. Publish the dashboard

Take [`fleet-status/index.html`](../fleet-status/index.html), replace the
example decision/session blocks with your real ones (even if just one
session to start), and publish it as a Claude artifact. Keep the resulting
link somewhere the hub session can find it again (pin it, or note the slug in
the hub's own notes).

## 4. Tell the hub to maintain it

Add a line to your hub's CLAUDE.md (already in the template) saying: after
aggregating worker status, edit and republish the dashboard artifact rather
than just describing status in chat. The hub needs edit access to the
artifact it published.

## 5. Run it

- Start worker sessions as usual.
- Workers report to the hub; the hub updates the dashboard.
- You check the dashboard link instead of switching between N session
  transcripts, and tap buttons to answer hard-stop questions instead of
  re-typing context in chat.

## Adapting it

Nothing here is Claude-Code-specific in principle — the dashboard is just an
HTML page with a "send text back" button, and the governance rules are a
checklist you could apply to any agent-coordination setup. If you're not
using Claude Code's artifact comment API, swap `comments.sendToClaude(...)`
for whatever your own channel is (a webhook, a file watch, a Slack message).
