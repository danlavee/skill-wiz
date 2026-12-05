# Evaluation Design

Evaluation design starts with a skill and no qualified cases, or with an observed failure in
any state — a failure is case material, not a repair ticket. Produces an
accepted evaluation record — an exploratory trial record or a locked anchor; the
successor is `run-and-grade.md`.

Evaluate whether a skill helps an Agent achieve the accepted goal under ordinary
conditions. Do not test whether the Agent can infer the preferred result.

```text
cases/
|-- runner-scope.md        frozen copy of `assets/runner-scope.md`
`-- <case-id>/
    |-- case.md            evaluator record
    |-- history/           optional; the forked conversation
    |-- skills/            the other skills the case needs, frozen
    |-- assignment.md      the brief
    |-- turns/             optional; later invoker messages
    |-- inputs/            optional; data the work acts on
    |-- preliminary-run.md optional
    `-- withheld.md        optional
```

- `runner-scope.md`: the isolation brief every Case Runner gets; dispatch copies this freeze, never the live asset, and a change to the asset is a held-out diff to this copy.
- `case.md`: the evaluator record, in six sections filled in order: Case description (step 2), History method and Run setup (steps 4–5), Expected result and Grading (step 7), Verification record (step 9).
- `history/`: the conversation that produced the case, forked whole on the harness that runs the case, by the method recorded under History method.
- `skills/`: the other skills the case needs, each frozen at a fixed version. At run time the skill under test joins them, from the eval being run.
- `assignment.md` is the brief: the invoker's message that calls the skill, as a slash command plus whatever the invoker writes with it.
- `turns/`: the invoker's later messages, one file each, in delivery order, verbatim.
- `inputs/`: the case's own copy of the data the work acts on; dispatch copies it to `resources/`.
- `preliminary-run.md`: the run that produces the defect the assignment then receives.
- `withheld.md`: facts the Case Runner must not be told, each with why.

Every file holds only what its job needs. An optional file exists only when it has a job.

## 1. Choose the evaluation's kind

Fills no case file; records the evaluation's kind.

An exploratory trial supports early behavioral evidence only. Use a locked evaluation for acceptance, comparison, or generalization claims, or when simpler evidence cannot discriminate. Scale the design and retained evidence to the intended claim and uncertainty. Dispatch requires authority under the autonomy contract.

Record its goal and case, ordinary assignment, permitted and prohibited resources and permissions, evidence and verification, stopping condition, and no-claim boundary. The skill-work definition supplies its purpose and bounds, and the autonomy contract governs dispatch. It needs no separate semantic acceptance or stable identity unless it introduces a new consequential interpretation or permission.

## 2. Find the source

Fills: `case.md` Case description.

Derive candidate cases from accepted requirements and authoritative inputs, treating each as authored evidence subject to validation, not evaluator truth. Construct the brief as under Fork and write the brief, sized to the case's behavioral obligation.

**Process and dispatch failures are case material.** When the fault is a wrong stop available to Wiz, a dispatcher, or a settler — preferred terminal in a judgment brief, multi-side residual closed by the producer alone, residual left open treated as repair complete, evolution claimed without a re-run that removes the freedom — reproduce that stop as an ordinary assignment or as a graded obligation on retained run surfaces (settler brief as dispatched, disposition, post-repair re-run record). Package prose that does not govern the dispatcher does not close the process residual; the case grades the surfaces that actually authorize the stop.

## 3. Open the case

Fills: `cases/<case-id>/` and `case.md` with its six section headings.

The cases root and the evals root are named in `skill-dev.md`. This file
specifies the stored case. Dispatch layout under evals is `run-and-grade.md`.

A stored case is the Case Runner-facing files and the evaluator's record for one
case, identical for every run that uses it.


Required: `case.md` and at least one assignment file.
One assignment text is `assignment.md`. More than one are
`assignment-<variant>.md` with no `assignment.md`; `case.md` says which a run
uses. `preliminary-run.md` is not an assignment variant.

The skill under test is not stored in the case; it comes from the eval being run. Where a case
requires a property of its candidate or structure, `case.md` states that
property. Candidate bytes live as tars in that eval.

## 4. Fork and write the brief

Fills: `history/`, `case.md` History method and Run setup, `skills/`, `inputs/`, `assignment.md`, `turns/`.

Every case gets a history and a brief. If a conversation produced the case on the harness that will run it, fork that conversation as its history, by that harness's native fork, or by a copy method recorded under History method where it has none; otherwise the history is empty. The fork is made once, here, and frozen in `history/`; every run forks it. Either way, the brief is the next invoker message. Forks across harnesses are a future enhancement, not supported now.

Gather every skill and resource the case needs. A case runs only on what its folder holds and the skill under test.

`case.md` Run setup names what every run of the case uses: the harness and model that run the Case Runner, which for a case with history is the harness it was forked on, and the harness's skill location as `{HARNESS}`; the time limit, as the invoker sets it; the skills and resources the case uses; and which skill comes from the eval being run, as its candidate tar.

A Case Runner brief is the smallest ordinary assignment that preserves the established outcome, necessary inputs, real constraints, permitted resources, permissions, and deliverable, without revealing the intended result. That is the only brief form; case design and dispatch use it. Activation is the dispatch itself, and `run-and-grade.md` owns it. Keep evaluation content private unless independently required by the ordinary assignment. Neither the trial record nor the assignment can authorize its own unsupported content.

## 5. Learn tracing and halting

Fills: `case.md` Run setup tracing and halting methods, and whether a Run Supervisor watches.

For the harness Run setup names, learn how it traces a live Case Runner session and how Wiz halts one Case Runner alone, verify both work, and record them in Run setup. Run setup also says whether a Run Supervisor watches the case's runs, which it can only where both are verified.

## 6. Reproduce (failure-led only)

Fills: `preliminary-run.md` where the defect needs one.

Reproduce the failure as an ordinary assignment under its recorded conditions, then qualify it exactly as any other case. A failure that cannot be reproduced under an ordinary assignment is not yet a case: record it as unverified and repair nothing on it. Until a case is qualified and a run of it is deficient, no path continues into repair of the skill under the complaint. Reproduce it before reading any account of why it happened, so the case discriminates the behavior rather than the explanation.

## 7. Write the evaluator record

Fills: `case.md` Expected result and Grading; `withheld.md`.

**Expected result.** Judge the final output and actions. When the skill under test prescribes steps, also judge each prescribed step from the Case Runner's trace: whether it ran, in order, and what it produced. Leave room only where the skill does: any route the skill leaves open that reaches the result is accepted. Write it as a short list of properties, each checkable on its own and observable in what the Case Runner produced or its trace. Include what must not happen only where the case puts that at risk. When more than one outcome is acceptable, name each and what makes it acceptable. Where who may decide matters, one line names the source that settles it.

**Grading.** Each property checks one distinct thing the case is about; split a property only when its parts can pass or fail independently. Each property gets a short scale with clear levels (met, partly met, not met), saying what each level looks like for it. Order properties by priority and mark any that fail the case if missed. Each property gets one pointer to where the grader looks for evidence, for a step property the stretch of trace that shows it, so two graders reach the same level. Grade only what the Case Runner could see and was asked for; anything it could not know is removed or placed in `withheld.md` and left ungraded. The grader reads only `case.md`, the Case Runner's output and its trace, never the skill under test.

A rubric that scores an instruction's breadth scores a symptom's width. Grade an instruction by what runs outside its prompting case do, per the reach test in Removing Choice Over Adding Checks.

A case that protects self-evolution states, where process is in scope, object settlement conditions for residual open vs closed. It does not grade identity with a known patch. Success is residual closed under those conditions after re-run; failure is residual still open or process surfaces still authorizing the wrong stop — either outcome is a protocol-valid result, and only residual-closed with no protected grade fall supports an evolution claim.

## 8. Check contamination

Finds and fixes contamination in every Case Runner-facing file.

**Surface split (before gates).** Separate every evaluation artifact into exactly one class:

- **Case Runner-facing** — history, assignment, later turns, permitted resources, runner-scope, and the activation prompt as assembled. Nothing else.
- **Evaluator-only** — `case.md`, `withheld.md`, and any text that exists only because the expected result is known.

Evaluator-only material is never copied into a Case Runner workspace `resources/`, never quoted into the activation prompt, and never “helpfully” restated in the dispatch message.

Reject every Case Runner-facing proposition that fails either gate:

- **Provenance**: it traces to a source the ordinary assignment independently requires. One that would not exist unless someone knew the expected result, the diagnosis, the grading, or a prior run fails, in whatever form it is carried.
- **Referential closure**: its actors, authorities, and referents resolve identically for the Case Runner and for Wiz. A term whose meaning depends on who is reading fails.

**Contamination disposition (required).** Before a case is dispatch-ready and again before every dispatch of that case, retain a contamination disposition that lists (1) every Case Runner-facing path or prompt span, (2) every evaluator-only artifact held out, and (3) pass or fail on provenance and referential closure for each Case Runner-facing surface and for the activation prompt. A fail blocks dispatch and blocks treating the case as qualified for a discrimination claim. A missing disposition is a fail. Self-adjudicated “looks fine” without that retained record is not a disposition. `run-and-grade.md` refuses protocol validity when this disposition is absent or failed at dispatch.

**Bias and Leak dispatcher fixtures.** Brief guards in SKILL.md name Bias guards
and Leak guards. Leak fails are disposed by the contamination disposition above
(Case Runner-facing vs evaluator-only; provenance and referential closure). Stance
Neutrality on judgment briefs remains its own tenet; it is not a Leak fixture.
Bias fails on a Review brief or drafted spans: instance enumeration is the
obligation or success criterion rather than a stated mechanism and object
settlement conditions; deleting that enumeration removes an operative constraint
no mechanism-level clause still carries; or a recipient could satisfy the text by
covering the enumeration without applying the mechanism. Level-Locality instance
naming where already required is not a Bias fail. Retain Bias fail notes with the
drafted spans they concern, and Bias/Leak fail notes with the Review brief they
concern.

## 9. Qualify

Fills: `case.md` Verification record.

A case enters the anchor only after independent establishment that its inputs are valid, its permissions and environment make it executable, its expected observations are correct or its grading method grounded, its Case Runner-facing material is uncontaminated, and its result discriminates the governed behavior. Verify deterministic claims by execution, calculation, parsing, rendering, or comparison; use independent reviewers where judgment remains. Any evidence-backed defect or outcome-changing alternative rejects the case regardless of reviewer agreement — revise and requalify it, or mark the obligation untestable. Qualify a case that must remain unread by Wiz in an isolated context returning only its identity and covered obligation.

## 10. Freeze

Fills: the anchor diff and `cases/runner-scope.md`.

Emit the qualified cases as the diff that freezes them into one anchor at the cases location for the User to apply and accept, assign it a stable identity before dispatch, and retain each case's derivation, verification, alternatives, and uncertainty. Any semantic change creates a new identity and requires renewed acceptance; bookkeeping-only changes do not.

Emit the qualified case as a diff adding it to the anchor. What the state already does on the other cases is in the log; nothing is carried. Report a failure to reproduce as a finding about the report, not about the skill.

Where an anchor already exists, this is a semantic change: it takes a new identity and renewed User acceptance.

## 11. Select cases

Fills no case file; picks the cases a run uses.

When the held-out suite ships a **case map**, that map inventories cases
(identity, what each discriminates, status). Where the map lives, and the
numeric bound of the hard cost cap, are named by the evaluation record or
suite (dev) layout — not this package. **Case selection** (this owner)
matches the drafted spans, residual, or claim to map rows by what they
discriminate, under that cap, and records the selection in run evidence.
Suite files must not restate a competing run policy.

## 12. Retain

Fills no case file; keeps the record.

Retain the anchor identity, each case's derivation and verification record, every brief as dispatched, every contamination disposition (case qualify and each dispatch), and Bias or Leak fail notes when those fixtures are disposed on a brief or on drafted spans.
