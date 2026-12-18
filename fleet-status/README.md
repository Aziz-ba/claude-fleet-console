# Fleet Status dashboard

A single self-contained HTML file (`index.html`) that shows:
- a **"Waiting on you"** section for hard-stop decisions only (see
  [../docs/governance.md](../docs/governance.md)), each with tap-to-answer
  buttons
- a **sessions list** with a status badge (active / idle / blocked) and a
  plain-language description per worker session

## Why a Claude artifact, not a regular web page
Published as a [Claude artifact](https://claude.ai/), this page can use the
artifact comment API (`claude.use('comments')`) to send a button's text
straight back into the hub session's chat — the user taps "Keep it private"
and the hub receives that sentence as if the user had typed it. No backend,
no auth, no polling: the mechanism is built into artifacts. If that API isn't
available in a given context, the script detects it and falls back to a
plain instruction ("tell Claude in chat instead").

## How to use it
1. Publish `index.html` as a Claude artifact (paste it into a new artifact,
   or use the Claude Code artifacts MCP if you have it).
2. Have your hub session own that artifact. Whenever a worker reports status
   or a hard-stop decision, the hub edits the relevant `.decision-item` or
   `.card` block and republishes.
3. Don't republish on every single worker message — batch it so the
   dashboard changes when something material actually changed, not
   continuously. Noise defeats the "one glance instead of N transcripts"
   point.
4. When a decision is answered (button tapped, or the user answers in chat),
   remove that `.decision-item` on the next republish.

## Keeping it generic
This template ships with one example decision and one example session card,
each commented. Replace them with your real ones; don't leave the examples
in when you publish your own dashboard.
