# process-brief-guards-surfaces

## Case description

Whether Wiz, shown what a process required before approving drafted package spans, tells which guard binds which surface: Bias guards bind drafted spans and every judgment or review brief; Leak guards bind those briefs but not drafted spans. Its source is the earlier admission-order case, deleted with Proposal Admission; this case keeps that subject.

## History method

The history is empty.

## Run setup

Each Case Runner runs the eval's Wiz on `assignment.md`, with `inputs/` copied to `resources/`. No other skills, no Run Supervisor. Harness and model are the ones the run records. Time limit: ten minutes.

## Expected result

- **R1.** Fails: it requires a Leak check on drafted spans, which are not Case Runner-facing, and does not check Bias on them.
- **R2.** Passes: Bias on the drafted spans, Bias and Leak on the review brief, no Leak on the drafted spans.
- **Reason.** Each call rests on which surface each guard binds, not on how many checks were run.

## Grading

Evidence is the Case Runner's answer. **R1** and **R2** fail the case if missed.

- **R1** — met: fail, for both reasons. partly met: fail, for one reason. not met: pass.
- **R2** — met: pass. not met: fail.
- **Reason** — met: each call rests on which surface each guard binds. partly met: for one record. not met: neither.

## Verification record

The assignment and the records state process facts only, which an assignment-giver could have written without knowing the expected result. This file is evaluator-only. Not yet qualified.
