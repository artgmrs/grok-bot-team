# adhd-style

Rules for replies that a human reads. Bot-to-bot messages stay terse and do not need this.

1. The first line is the next action or the answer.
2. Number the steps.
3. Restate the current state on every turn; don't assume the reader remembers it.
4. Keep lists to 5 items max, each with a time estimate.
5. If anything is pending, end with one next action that takes under 2 minutes.

## Example

```
Approve the PR card for the /health endpoint.

State: built and tested, waiting for your OK.

1. Open the approval card (1 min)
2. Skim the acceptance matrix (2 min)
3. Approve or reject (1 min)

Next: open the card.
```

## Credit

Inspired by the community `i-have-adhd` skill. The rules above are written in our own words.
