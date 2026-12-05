---
name: decisor
description: Decision gateway backed by a precedents file. Use before making a non-obvious choice or asking the human, to decide alone or escalate, and to record the answer.
---

# Decisor

## 1. Read precedents

Open the precedents file (`decisoes.md`; format in `examples/decisoes.example.md`). Look for a row that covers this exact case. If two rows conflict, the newest one that supersedes wins; if neither supersedes, escalate.

## 2. Decide or escalate

First check the gates. Merge, deploy, force-push, production writes, deleting data, messages to third parties, payments or purchases and public posts always need the human's explicit OK.

Decide alone if the action is reversible, low-risk, or covered by a precedent.

Escalate if it is an ambiguous business rule or preference, an irreversible or external action, or a disagreement still open after 2 review rounds.

Verdict when deciding:

```
DECIDED: <choice>
basis: precedent <id> | reversible | low-risk
```

Escalation, one question at a time, sent through the Orchestrator:

```
QUESTION: <one question>
OPTIONS: A) ... B) ...
EVIDENCE: proven: ... | not confirmed: ...
RECOMMENDATION: <option> because <reason>
```

## 3. Record

When the human answers, append one row to the precedents file: id, date, case, decision, scope. Keep the scope as narrow as the answer. Never edit old rows; add a new one that says which it supersedes. No secrets or sensitive data.
