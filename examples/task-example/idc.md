# Task record: health-endpoint (EXAMPLE)

> Illustrative record for [spec.md](spec.md). Nothing here was run; `<...>` marks what a real record fills in.

## Plan

1. Write failing tests for criteria 1 to 4.
2. Add the route outside the auth middleware.
3. Run the full suite.
4. Commit locally.

## Mode

Light: small change, one repo, no auth logic change, no migration, billing or data-loss risk.

## Acceptance matrix

| Criterion | Proof | Result |
| --- | --- | --- |
| 1. `GET /health` returns 200 | test `health returns 200` | <pass/fail> |
| 2. Body is `{"status":"ok"}` | test `health body is ok` | <pass/fail> |
| 3. No authentication needed | test `health works without credentials` | <pass/fail> |
| 4. No database query | test `health does not touch the database` | <pass/fail> |
| 5. Full suite passes | `<TEST_COMMAND>` output on `<SHA>` | <pass/fail> |

## Engine and notes log

| When | Engine | Note |
| --- | --- | --- |
| start | Claude Code (sonnet) | plan and failing tests |
| mid-task | OpenCode (`opencode-go/<model>`) | fallback: Claude Code quota hit; human told in one line |
| end | OpenCode (`opencode-go/<model>`) | suite run, local commit |

## Final report

```
STATUS: <READY_TO_SHIP | BLOCKED | NEEDS_DECISION>
branch: <OWNER>/health-endpoint
tested: <SHA>
suite: <TEST_COMMAND> → <result>
1-4. endpoint behaviour → route tests → <result>
5. full suite → suite output → <result>
missing: push and PR, waiting for approval card
```
