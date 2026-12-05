# grok-bot-team

A small team of specialised Grok Bots with explicit hand-offs, a decision gateway and approval gates.

Single-agent chats don't scale to real work: context bloats, risky actions slip through, and nobody owns decisions.<br>
This repo shows how to split the work across Grok Bots, with Grok as orchestrator and Claude Code/OpenCode as coding engines.

```mermaid
flowchart TD
    H([Human]) <--> O[Orchestrator]
    O -->|code| A[Artífice]
    A -->|full mode| Q[Quality]
    Q -->|rejects, max 2 rounds| A
    O <--> R[Routines]
    O <--> S[Social]

    O -.-> D{{Decisor}}
    A -.-> D
    Q -.-> D
    R -.-> D
    S -.-> D
    D -->|escalates| O
```

Escalations travel from Decisor to the Orchestrator, and only the Orchestrator talks to the human.

<!-- DEMO GIF 60s -->
Demo coming soon

## Where Grok fits

- **A Grok Bot chat is the orchestrator brain and the only human interface.** You talk to it; the other bots don't talk to you.
- **Each role is its own Grok Bot**, created with a pasted persona.
- **Grok handles** triage, memory, approval cards and connectors (GitHub).
- **Claude Code and OpenCode do the heavy coding** on the bot's machine, to save quota.
- **Grok is the coordinator, not the code engine.**

| Role | Job | Persona |
| --- | --- | --- |
| Orchestrator | Triage, quick answers, delegation, only bridge to the human | [personas/orchestrator.md](personas/orchestrator.md) |
| Decisor | Decides what is safe to decide, escalates the rest, keeps precedents | [personas/decisor.md](personas/decisor.md) |
| Artífice | Single dev bot: plan, implement, review | [personas/artifice.md](personas/artifice.md) |
| Quality | QA and reviewer bot, full mode only | [personas/quality.md](personas/quality.md) |
| Routines | Recurring jobs | [personas/routines.md](personas/routines.md) |
| Social | Drafts social posts, never publishes without approval | [personas/social.md](personas/social.md) |

## How to run

1. Create the bots in Grok Bot, pasting the files in [personas/](personas/) and replacing the `<PLACEHOLDERS>`.
2. Install and log in Claude Code and/or OpenCode on the bot's machine: see [docs/login-headless.md](docs/login-headless.md), then give the bots the rules in [protocols/flow.md](protocols/flow.md) and [protocols/dev-protocol.md](protocols/dev-protocol.md).
3. Send the first task to the Orchestrator, using [examples/task-example/spec.md](examples/task-example/spec.md) as a template.

## Repo layout

- `personas/`: ready-to-paste system prompts, one per role
- `protocols/`: team flow, global gates, dev protocol
- `skills/`: Decisor skill and the human-facing writing style
- `examples/`: example precedents file and an example task
- `docs/`: case study and headless login how-to
- `release/`: release notes, repo topics, good first issues

## Case study

[docs/case-study.md](docs/case-study.md): what the team did on 2026-12-05.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

## Author

Arthur Guimarães ([@artgmrs](https://github.com/artgmrs))
