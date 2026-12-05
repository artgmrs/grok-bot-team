# Good first issues

## 1. Record the demo GIF

**Body:** The README has a demo placeholder. Record a short walkthrough of one task going from the human to a final report, using the fictional demo app.

- [ ] Shows Orchestrator, Artífice and the final report
- [ ] Uses only fictional data
- [ ] No ids, local paths, login links or secrets visible
- [ ] Replaces the placeholder in `README.md`

## 2. Add a full-mode example task

**Body:** The current example covers light mode. Add a fictional task that needs full mode, including the hand-off to Quality and one rejection round.

- [ ] Spec with numbered, testable acceptance criteria
- [ ] Hand-off message follows `protocols/dev-protocol.md`
- [ ] Rejection list follows `personas/quality.md`
- [ ] Clearly marked as EXAMPLE

## 3. Add an example Routines job list

**Body:** Show how to describe recurring jobs: schedule, what to check, what counts as a change, and what to do on failure.

- [ ] New file under `examples/`
- [ ] Fictional jobs only
- [ ] Includes a critical alert that is re-checked or sent to Decisor
- [ ] Linked from `README.md`

## 4. Add an escalation walkthrough

**Body:** Show one full escalation: a bot asks Decisor, Decisor escalates, the human answers through the Orchestrator, and a precedent is appended.

- [ ] Uses the escalation format in `protocols/flow.md`
- [ ] Evidence is split into proven and not confirmed
- [ ] Ends with the new precedent row
- [ ] Clearly marked as EXAMPLE
