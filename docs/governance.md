# Governance model

This is the rule set that makes it safe to let a hub session delegate work to
several worker sessions without babysitting each one. It's deliberately small:
four rules, each doing one job.

## 1. Hub-relay authority

Worker sessions don't message the user directly for routine coordination.
They report status and escalate blocking questions **to the hub**, which
aggregates everything into one place (the Fleet Status dashboard) and relays
to the user. This keeps the user's inbox/chat from being fragmented across N
sessions, and gives the hub a single point to apply consistent judgment before
surfacing something.

Exception: if a worker is truly blocked and the hub is unreachable or slow,
it can ask the user directly — but it still logs that it did, so the hub's
view stays accurate.

## 2. No self-spawned sub-sessions

Only the hub starts new sessions. A worker that decides it wants parallel
help asks the hub for a new session rather than spawning one itself.

Why this matters: unchecked recursive spawning is how a multi-session setup
turns into an unaccountable swarm — nobody can answer "what is currently
running and why" once sessions start creating sessions. One spawn point keeps
that question answerable.

## 3. Autonomy on routine, reversible decisions

Workers don't need to stop and ask for every small technical choice (file
layout, naming, which library, how to structure a function). If it's
reversible and inside the scope the user already approved, the worker decides
and keeps moving, logging the decision for visibility.

Why: asking permission for every small step defeats the point of delegating.
The cost of a wrong reversible decision is low; the cost of constant
interruption is high.

## 4. A fixed hard-stop list — always needs the user's explicit, one-time "yes"

Regardless of how much autonomy a worker otherwise has, these categories
always pause for explicit user confirmation, every time, no standing
pre-approval:

- **Deletions** — anything that destroys data and can't be trivially undone
- **Payments / money movement** — purchases, transfers, subscriptions
- **Sending messages on the user's behalf** — email, DMs, posts, PRs to
  someone else's repo
- **Account / credential actions** — creating accounts, entering passwords,
  granting OAuth scopes, pushing to a new public repo
- **Physical-world actions** — anything with an effect outside the computer
- **Genuine ambiguity about what the user wants** — when the worker's own
  research can't resolve it, that's a decision point, not a place to guess

A worker always does the parts of a task it *can* do under the other three
rules, then stops cleanly at the hard-stop item and asks — it doesn't block
the whole task waiting on one risky step.

## How the dashboard fits in

The [Fleet Status dashboard](../fleet-status/) is the visible surface of this
model: one page showing every session's current state, and a "waiting on you"
section listing only the hard-stop items above, each with tap-to-answer
buttons. The user can glance at the dashboard instead of reading N
transcripts, and answer a decision with one tap instead of reconstructing
context to type a reply.
