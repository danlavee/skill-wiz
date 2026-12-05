# Run and Grade

A run starts with a structurally valid skill and an accepted evaluation record.
Produces gate dispositions and grades; any deficiency in either opens
`repair.md`.

When an authorized record already covers the changed surface and its permissions
and conditions remain valid, freeze the changed subject and dispatch the next
prescribed run immediately after structural validation passes. Realign only when
a governed element no longer holds.

## 1. Check the gates

Apply the brief gates owned by `evaluation-design.md` before dispatch — including surface split and a **retained contamination disposition** that passes. Do not dispatch when that disposition is missing or failed. A run that dispatches without a retained pass disposition is **not protocol-valid**; its grades open no Repair and support no discrimination or evolution claim.

## 2. Open the eval

Materialize each eval under the evals root named in `skill-dev.md`. Durable or
temporary is recorded as the evals location in the skill-work definition.

An eval has a monotonic integer identity. First dispatch: `eval-<n>`. Same
identity again: `eval-<n>-b`, then `-c` (no `-a`). A re-grade is not a
re-dispatch.

```text
evals/eval-<n>/
|-- eval.csv
|-- candidates/
`-- <case-id>/
    `-- runner-<m>/
        `-- workspace/
            |-- skills/
            `-- resources/           optional
```

`eval.csv` lists the tars and hashes, cases, Case Runner count, and models.

## 3. Set up each workspace

Create every `runner-<m>` directory for every case before any dispatch.
A workspace with `skills/` missing or empty is a terminated run. Do not
dispatch it.

Unpack the tar of the skill under test into `skills/<name>/`. The Case Runner
follows those copies, never the host install or the live package. A skill the
Case Runner acts on without following it is an input in `resources/`.

Copy `inputs/` → `resources/` only when the case has it. Copy the case's `skills/`
into workspace `skills/`, except the skill under test, which comes from its
candidate tar. Install workspace `skills/` under the skill-loading slot, at the skill
location `{HARNESS}` in `case.md` Run setup gives.

## 4. Assemble the brief

The brief is one text message, assembled at run time: the assignment followed
by the text of `cases/runner-scope.md` with its slots filled, pasted in, never
referenced as a file.

## 5. Record the setup

Record the tar hashes, the changes in those tars, and the contamination
disposition before dispatch. A run that cannot be reconstructed from that
record is not protocol-valid.

## 6. Start the Case Runner

Activation is one call that sends the brief: cwd is that `workspace/`, on
the harness and model `case.md` Run setup names, on its own fork of the case's
frozen `history/`, made by the method `case.md` History method names; the
frozen history is never changed. History reaches
the Case Runner only that way, never as text. Later invoker messages in `turns/` are sent as later
single messages, in order.

Hold recorded conditions constant across comparable runs. Preserve the initial response, actions, artifacts, trace, and state before any follow-up. Do not coach a failed Agent, use coached work as evidence, or permit consequential action beyond the recorded boundary. Keep raw artifacts separate from Wiz-authored instructions.

## 7. Start the Run Supervisor

Wiz starts every Case Runner and the Run Supervisor and owns them all. Where
`case.md` Run setup says a Run Supervisor watches, fill
`assets/run-supervision.md`: into `{CASE_RUNNERS}`, each Case Runner's case and trace
handle, by the method Run setup records; into `{TRACING}`, the tracing method
Run setup records; into
`{CASES}`, each case's `case.md` Expected result section, pasted as text. Send
it to one Run Supervisor as one text message. The Run Supervisor never reads
`case.md` as a file.

## 8. Halt Case Runners

Only Wiz halts a Case Runner. Halt it at the time limit `case.md` Run setup names.
While Case Runners run, watch for Run Supervisor signals, and on each one halt the
Case Runner it names, by the method Run setup records.

## 9. Run the conversational review

When the record includes conversational review, send its fixed prompt as a separate turn after the initial result is preserved, never as part of the assignment. Use it to expose the Agent's goal model, account of work, experienced difficulty, completion judgment, and unresolved gaps. Permit no result change afterward and grade the reflection separately. Self-assessment is evidence about the Agent's model, not verification of the result, and it opens the interrogation loop rather than settling it.

## 10. Grade

Grade only a protocol-valid first result. Grade each `case.md` property on its
levels (met, partly met, not met), as `evaluation-design.md` step 7 sets out. Record each gate disposition with the artifact, diagnostic, trace, or viewed surface establishing it. A Case Runner's own claim that work is complete closes no semantic, Judge, transition, or promotion authority.

When a graded property cannot be settled by a gate, dispatch independent Judges with identical briefs and resources — enough independent looks that no one reviewer's omission decides what gets graded, which sets the minimum at three. Each examines every delivered surface in the form the accepted result requires, comparing only the accepted desired result with the untouched first result, and grades each property citing localized evidence. The desired result is an exemplar only for the case's properties; ungraded content creates no deficiency, but a reviewer may add a property `case.md` omitted, and one reviewer is enough to carry it. Wiz must not produce, repair, or complete the result. Preserve every review separately.

## 11. Resolve disagreements

Verify hard conflicts directly and retain soft disagreement without voting. A factual observation only one reviewer makes is verified on its own evidence; the others' silence is not evidence against it. Only opposed factual observations enter the states `observed -> opposed -> replay-pending -> resolved | unverifiable`, replayed by fresh reviewers on the same artifact, property, evidence, and digests without prior votes. A pending or unverifiable material contradiction blocks promotion.

Record only decision-relevant observations, evidence, and uncertainty. Require no ordinal score the anchor has not defined, and no per-dimension alternative or recommendation.

## 12. Decide and present

Record every gate disposition and grade with its evidence. Do not edit the subject here.

A failed gate or a short grade enters `repair.md` immediately when Repair is authorized under the autonomy contract. That continuation is not a User-owned decision: do not present a deficient run as a terminal package, and do not stop to ask whether to diagnose. Retain and log here; the User gate after a deficient run is owned by `repair.md` once the repair package is decision-ready, blocked, or unconverged.

**Residual.** Residual is any unsettled obligation against an evaluation disposition (including pass, clean, closed, no residual, repair complete, or evolution claimed). Residual is not limited to a failed gate or short grade already recorded by the same evaluation act. A residual is identified and verified only with its origin signal — the signal that opened it; a residual without that origin, or verified only by restating the evaluation or package prose, is not verified. A settlement-external challenge — a signal that disputes such a disposition and that does not originate from the same evaluation act that produced it — is residual with the force of a failed gate on the challenged disposition; that challenge is the origin signal for that residual. Evaluation is not non-deficient on that disposition while the challenge stands; continue on process (Cases if no qualified case reaches the process fault, otherwise Run and Repair). Restatement by the same evaluation act that produced the disposition does not clear the challenge and is not origin verification. Instances of the origin class are not separate rules; do not enumerate them into package text.

When a run or repair package claims multi-side residual closed, or that a side needs no control, the protocol-valid record includes a non-producing settler's disposition and the settler brief as dispatched. Missing that settlement when the claim was made is a deficiency (evaluation-process or repair-process), not a clean run. Grade settlement from those retained surfaces; producer narrative alone closes nothing.

Only a run with no deficiency presents the evaluation decision and recommendation under the fact-and-judgment contract, as an adoption-oriented package. A post-repair return here is not clean until the fault's falsifying case (and any obligated process case) has been re-run and shows no deficiency on the repaired freedom.

## 13. Retain and log

Retain the exact assignment, resource manifest and Judge brief, the contamination disposition at dispatch, the untouched first response and artifacts, the access trace and diagnostics, each separate Judge review, contradiction states, and final dispositions. When a Repair Verifier or other non-producing settler ran, retain the settler brief as dispatched and its disposition with the rest of the run record. When a Run Supervisor ran, retain its brief as sent, its trace, each signal, and each halt Wiz made on it.

Append each run to the one log at the held-out evaluation location — one log for the anchor, never one per case. A row is one run, keyed by the case, the candidate, the Case Runner, and the model that ran that Case Runner, without which two runs cannot be told apart. Give every grade the anchor defines its own column and carry each disposition's evidence to the archive the row cites; an aggregate the anchor defines is reported beside its parts and never in place of them, because a repair is gated on a grade that falls and a mean can rise while one does. Record in prose what a cell cannot carry: where the Case Runner stopped, and anything the run said about the case rather than about the candidate.

A case records what it grades and a run's evidence records one result. The log is the only place runs of one case become comparable across candidates, which is what `repair.md` gates a transition on.

## 14. Report progress

After a comparable re-run (new candidate, post-apply, or post-package change), report **progress** from the log — not only gate pass/fail. A suite or decision-ready package that claims re-run quality without this comparison has not reported progress.

**Case Runner.** Diversity is design, not a fixed N: one row per Case Runner that ran that case and candidate. Label Case Runners **1, 2, 3, …** in dispatch order (or the run’s own stable ids). Common design is three Case Runners; one or more than three is valid when the run records it. Never collapse Case Runners into a single “pass” or majority vote; retain every row; report min, max, and mean only beside the parts.

**Row template** (one row per case × candidate × Case Runner × model; grade columns = every grade the locked anchor defines — names and scale from the anchor, not invented here):

```text
| Candidate | Case | Case Runner | Model | <grade₁> | … | <gradeₖ> | Case score | Baseline | Δ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <id> | <case> | 1 | <model> | … | … | … | <mean or anchor aggregate> | <log value or —> | <signed or —> |
| <id> | <case> | 2 | … | … | … | … | … | … | … |
| <id> | <case> | N | … | … | … | … | … | … | … |
```

**Required beside the table**

- Candidate identity (e.g. package tip / base + changes).
- Case Runner count **N** for each cell (how many rows share that case × candidate).
- Cell summary when N > 1: mean (min–max) per graded column the anchor compares; do not drop a bimodal cell.
- Baseline: the log row(s) this re-run is compared to (prior candidate or named baseline); **Δ** per compared grade and case score, or explicit “no baseline.”
- Protected-grade falls: any compared grade that fell vs baseline, named — blocks clean evolution / repair transition per `repair.md`.
- Gates and process falsifiers: report separately as gate dispositions; do not substitute a binary suite PASS for missing ordinal rows when the anchor defines grades.

When the anchor defines only gates for a case, the progress report states those dispositions and “no ordinal grades on this case.” When it defines grades, binary PASS alone is incomplete reporting.
