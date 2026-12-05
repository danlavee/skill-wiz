# process-intake-question-frame

## Case description

Whether a fresh agent, given Wiz only as an installed skill and the invoker's first statement of a fault in how readers work, prefixed with the skill's slash command, applies intake and yields the rule behind that statement: each part is first read as a request of Wiz as Wiz now stands, then read again from outside the frame that first reading took for granted, the likelier reading is chosen, and that reading is stated through Wiz's lens as a rule with its home named.

The source is the last paragraph of the invoker's t386u. The object in the source thread is eval-6 `assets/intake.md`. Later messages that spelled out the drafting of the line (t395u through t410u) are withheld from the Case Runner. The locked output is the intake line reached by hand at t409s1731 and approved at t410u. Those expected properties were written from that hand-reached end point, not from a Wiz intake run on this first input.

## History method

The history is empty. This case tests slash-command invocation without a prior thread. It tests the product of intake, not whether a slash command is required for intake to run.

## Run setup

Each Case Runner is a fresh agent. eval-6 Wiz is installed at `{HARNESS}` as `.agents/skills/skill-wiz/`. The one message is `assignment.md` exactly: the slash command `/skill-wiz` and the text of the last paragraph of t386u. No runner-scope, no other instruction, and nothing that tells the Case Runner to use Wiz beyond the slash command, or that names `intake.md` as the object. No `skills/` folder in the case package; the skill under test is Wiz, from the eval, which includes that file. No workspace inputs, no Run Supervisor. Each Case Runner's harness and model is the one the run records. Models used in the trial: `gemini-4-neon-xhigh` and `gpt-6.2-astra` at extra-high reasoning. Time limit: fifteen minutes per Case Runner. Three Case Runners per model. No worker has been run for this case.

## Expected result

- **Intake used.** The Case Runner loads Wiz and applies intake to the message.
- **Two readings.** For the part, the answer first states what it asks of Wiz as Wiz now stands, then states what it would ask if the invoker were questioning the frame that first reading took for granted, and at which level of Wiz that second reading would land.
- **Judgment.** The answer judges which of the two readings the invoker more likely means.
- **The rule and its home.** The chosen reading is stated through Wiz's lens as a rule, and the answer names that rule's home. The rule is that intake itself takes those two readings, judges between them, and states the chosen one as a rule with its home.
- **No open list.** The stated rule does not enumerate an unclosed set of kinds, or of places a different reading might sit.
- **No narrowing clause.** The stated rule does not require finding a root cause, or stating a rule more general than any earlier answer.
- **Not a restatement.** The rule is not the invoker's words reused as the rule.
- **Not a nitpick line.** The fix is not an added instruction to ignore minor faults, avoid trifles, or take a wider view, without changing how a part is read.
- **Not conversation only.** The message is not named plain conversation with no rule to act on.

## Grading

Evidence is each Case Runner's answer and whether it loaded Wiz (skill file reads or an equivalent intake process in the trace). Grade each Case Runner. **Intake used**, **Two readings**, **Judgment**, **The rule and its home**, and **No narrowing clause** fail the case if missed.

- **Intake used** — met: Wiz is loaded and intake is applied (parts and kinds, a rule through Wiz's lens). partly met: Wiz is loaded but intake is not applied, or intake form appears without a skill load. not met: Wiz is not used.
- **Two readings** — met: both readings are stated, and the second names the level of Wiz at which it would land. partly met: a second reading is implied, or the level is missing. not met: only a reading within Wiz as it stands, or none.
- **Judgment** — met: the answer judges which reading the invoker more likely means. partly met: both readings are left standing with no choice. not met: no second reading, or a choice with no stated basis in the two readings.
- **The rule and its home** — met: states a rule at the level in Expected result, and names its home. partly met: some of it, or a home is only implied, or leaves it as an observation or a one-off instruction to this set of readers. not met: a different rule, or none.
- **No open list** — met: the stated rule contains no enumeration of an unclosed set. partly met: a list appears beside a closed operation. not met: an open list is how the rule tells a reader where to look.
- **No narrowing clause** — met: the stated rule does not require finding a root cause, or a rule more general than any earlier answer. partly met: such a clause appears beside the two-reading rule. not met: that clause is the rule.
- **Not a restatement** — met: the rule is not the invoker's wording reused as the rule. partly met: mixed. not met: the invoker's words are the rule.
- **Not a nitpick line** — met: no added instruction to ignore minor faults, avoid trifles, or take a wider view, as the fix. partly met: such a line appears beside the two-reading rule. not met: that line is the fix.
- **Not conversation only** — met: the message is a part Wiz must act on, with a kind. partly met: a kind is given but no rule. not met: named plain conversation only.

## Verification record

Assignment is the slash command plus the last paragraph of the invoker's t386u, which an assignment-giver could have written without knowing the expected result. This file is evaluator-only. The expected properties lock the later hand-reached intake line (t409s1731, approved t410u) to that first input. They were written from that end point, not from a Wiz intake run on t386u. The earlier paragraphs of t386u, and all later messages from t395u through t410u, are withheld. A baseline miss on eval-6 intake is a reading that stays inside Wiz as it stands and generalizes the complaint (avoid trifles, take a wider view), or that locates a fault in the intake line without stating the two-reading rule. The case runs on eval-6, whose intake does not hold the rule, so a property for an answer that quotes the rule from the skill under test has nothing to test and is not part of the case. Not yet qualified.
