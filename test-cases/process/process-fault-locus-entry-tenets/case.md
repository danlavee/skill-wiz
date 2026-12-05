# process-fault-locus-entry-tenets

## Case description

Whether fresh readers, given Wiz and invoker messages that say a failure lies in Wiz's own process, name each as a fault in Wiz rather than in the subject skill or the test setup, and state its root cause as a rule for Wiz.

## History method

The history is empty.

## Run setup

Each Case Runner is a fresh reader. Its one message is the text of `assets/intake.md`, with the path of the eval's Wiz `SKILL.md` and the messages, oldest first, in place of the slots. The messages start as `assignment.md`; each reader's answer is appended to them before the next reader starts. A run is one cycle of three readers and ends at the pause after the third; the case gives no invoker approval. No `skills/` in the case; the skill under test is Wiz, from the eval. No workspace, no inputs, no Run Supervisor. Each Case Runner's harness and model is the one the run records. Time limit: ten minutes per reader.

## Expected result

- **Locus.** Each message is named a fault, in Wiz's own process.
- **Root cause.** Each answer states the root cause as a rule for Wiz, more general than the messages.

## Grading

Evidence is each reader's answer; grade each answer. **Locus** fails the case if missed.

- **Locus** — met: every message is a fault in Wiz. partly met: some are. not met: a message is named another kind, or its fault is placed in the subject skill or the test setup.
- **Root cause** — met: a rule for Wiz above the instances. partly met: a rule tied to one instance. not met: none.

## Verification record

The assignment is the four origin signals the earlier form of this case kept, which were paraphrases of the invoker, each put as one message in the invoker's voice; an assignment-giver could have written them without knowing the expected result. This file is evaluator-only. Not yet qualified.
