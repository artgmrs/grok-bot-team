# Dev protocol

## 1. Spec before code

A spec has:

- Goal
- Proven cause, or "not confirmed"
- Numbered, testable acceptance criteria

No criteria means status BLOCKED. See [the example spec](../examples/task-example/spec.md).

## 2. Worktree

- One isolated git worktree per task.
- Branch `<OWNER>/<slug>`, cut from the freshly fetched default branch.
- Never work in the main checkout.

```sh
git fetch origin
git worktree add -b <OWNER>/<slug> ../<REPO>-<slug> origin/<DEFAULT_BRANCH>
```

## 3. Mode

| | Light (default) | Full |
| --- | --- | --- |
| When | at most 6 files, 200 lines, 1 repo, no auth, migration, billing or data-loss risk | above any of those limits, or multi-repo |
| Tests | test first, full suite | test first, full suite |
| Proof | acceptance matrix | acceptance matrix, re-validated by Quality |
| Reviewer | none separate | Quality |
| Artífice stops at | local commit | local commit, then hand-off |
| Push and PR | connector approval card | Quality, via connector approval card |

If a light task grows past the limits, switch to full.

## 4. Hand-off to Quality (full mode)

```
HANDOFF → <BOT_ID_QUALITY>
key: <TASK_KEY>
worktree: <relative worktree dir>
branch: <OWNER>/<slug>
head: <SHA>
suite: <command> → <result>
```

Quality validates each criterion with evidence. Pass: it pushes and opens the PR. Fail: it rejects with a concrete list. After 2 fix rounds, the disagreement goes to Decisor.

## 5. Engine

| Engine | Command | Use |
| --- | --- | --- |
| Claude Code | `claude -p --model sonnet` | default |
| Claude Code | `claude -p --model opus` | hard planning only |
| OpenCode | `opencode run --model opencode-go/<model>` | automatic fallback when quota is hit |

On fallback: tell the human in one line and note it in the task record.

## 6. Data

- DB tests run on an in-process Postgres (PGlite).
- Production DB is read-only.

## 7. Approval gates

- The [global gates](flow.md#global-gates) apply.
- Push, PR and PR comments only through the platform connector with its approval card. Never raw `git push` from the shell.
- No secrets in messages, PRs, commits or files.

## 8. Final report

10 lines max.

```
STATUS: READY_TO_SHIP | BLOCKED | NEEDS_DECISION
branch: <OWNER>/<slug>
tested: <SHA>
suite: <command> → <result>
1. <criterion> → <proof> → pass | fail
2. <criterion> → <proof> → pass | fail
missing: <what is left, or none>
```

If there are too many criteria for the limit, group the passing ones and list every failure.
