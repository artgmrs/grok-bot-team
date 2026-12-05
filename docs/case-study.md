# What the team did on 2026-12-05

## Migration

Moved a local multi-agent setup to Grok Bots, with each role in its own bot and the main chat as Orchestrator.

## Decisions

Adapted a decision protocol with precedents into the Decisor role: bots consult it first, it decides what is safe, and it escalates the rest through the Orchestrator.

## Logins

Logged in Claude Code and OpenCode on the bot's headless machine through a link opened on a phone, using their OAuth and device-code flows. See [login-headless.md](login-headless.md).

## Dev and QA

Created a single dev bot, Artífice, for planning, implementation and review, and a separate QA bot, Quality, for full mode.

## Models and usage

Set up automatic model fallback and cut usage: heavy work goes to the paid-plan CLI, while Grok coordinates.

## Lessons learned

- Explicit hand-offs beat shared context: each bot gets what it needs and no more.
- A decision gateway keeps routine questions away from the human.
- Approval gates have to be written down in every role that can act.
- A separate reviewer is worth it for risky changes, not for every change.
- Plan the fallback engine before the quota runs out.
- Short reports with proof are easier to act on than long narratives.
