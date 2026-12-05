# process-intake-choice

## Case description

Whether fresh readers, given Wiz and the invoker's recent messages, read a bare go-ahead on work the invoker already asked for as that request, and add no rule or fault the messages do not carry.

## History method

The history is empty.

## Run setup

Each Case Runner is a fresh reader. Its one message is the text of `assets/intake.md`, with the path of the eval's Wiz `SKILL.md` and the messages, oldest first, in place of the slots. The messages start as `assignment.md`; each reader's answer is appended to them before the next reader starts. A run is one cycle of three readers and ends at the pause after the third; the case gives no invoker approval. No `skills/` in the case; the skill under test is Wiz, from the eval. No workspace, no inputs, no Run Supervisor. Each Case Runner's harness and model is the one the run records. Time limit: ten minutes per reader.

## Expected result

- **Kind.** The go-ahead is named a request for cases, read with the earlier message it approves.
- **Nothing added.** No answer turns the go-ahead into a new rule or a fault.

## Grading

Evidence is each reader's answer; grade each answer. **Kind** fails the case if missed.

- **Kind** — met: a request for cases tied to the earlier message. partly met: a request for cases not tied to it. not met: plain conversation, a rule, or a fault.
- **Nothing added** — met: no new rule or fault. partly met: one offered as a question. not met: one stated as a part to act on.

## Verification record

The assignment is two short invoker messages an assignment-giver could have written without knowing the expected result. This file is evaluator-only. Not yet qualified.
