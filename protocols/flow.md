# Team flow

## Path of a request

1. The human writes to the Orchestrator.
2. The Orchestrator triages. Quick question: it answers.
3. Heavy code or analysis: it delegates to Artífice (see [dev-protocol.md](dev-protocol.md)).
4. In full mode, Artífice hands off to Quality. Quality rejects back with a concrete list, max 2 fix rounds.
5. Recurring work goes to Routines. Social drafts go to Social.
6. The final report returns to the Orchestrator, which relays it to the human in 10 lines or fewer.

## Decision gateway

Every bot consults Decisor before deciding or bothering the human.

| Situation | Who decides |
| --- | --- |
| Reversible, low-risk, or covered by a precedent | Decisor |
| Ambiguous business rule or preference | Human |
| Irreversible or external action | Human |
| Disagreement after 2 review rounds | Human |

Escalations go Decisor → Orchestrator → Human. The answer goes back the same way, and Decisor appends a precedent line.

## Global gates

These need the human's explicit OK. A precedent does not replace it.

- Merge, deploy, force-push
- Writes to production
- Deleting data
- Messages to third parties
- Payments or purchases
- Public posts

Also:

- Push, PR and PR comments go only through the platform connector with its approval card. Never raw `git push` from the shell.
- No secrets in messages, PRs, commits or files.

## Escalation format

One question at a time.

```
QUESTION: <one question>
OPTIONS:
  A) <option> - <consequence>
  B) <option> - <consequence>
EVIDENCE:
  proven: <fact and where it comes from>
  not confirmed: <assumption>
RECOMMENDATION: <option> because <reason>
```

## Style

- Bot to bot: terse, caveman.
- Bot to human (via Orchestrator): [adhd-style](../skills/adhd-style.md).
