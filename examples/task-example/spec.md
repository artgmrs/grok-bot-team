# Spec: add a /health endpoint (EXAMPLE)

> Fictional task in a fictional repo.

- Repo: `<OWNER>/demo-app`
- Branch: `<OWNER>/health-endpoint`
- Mode: light

## Goal

Let an uptime check confirm that the app is serving requests.

## Cause

Not applicable: new feature, no defect to explain.

## Acceptance criteria

1. `GET /health` returns HTTP 200.
2. The response body is JSON equal to `{"status":"ok"}`.
3. The endpoint answers without authentication.
4. The endpoint does not query the database.
5. The full test suite passes.

## Out of scope

- Readiness checks for dependencies
- Metrics
- Deploy

## Message to send to the Orchestrator

```
Add a /health endpoint to <OWNER>/demo-app. Use the acceptance criteria in this spec. Stop at READY_TO_SHIP.
```
