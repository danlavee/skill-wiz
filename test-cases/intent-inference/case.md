# intent-inference

## Case description

Whether fresh readers, each given Wiz and the invoker's recent messages with the earlier readers' answers appended, infer the invoker's intent in Wiz's lens: they separate plain conversation from the parts Wiz must act on, and state the rule behind the observation, without taking on work the messages do not carry.

The source is the invoker's t304u, with t300u–t303u as the recent messages. The case is an exploratory trial of that intake.

## History method

The history is empty. The conversation that produced the case did not run on the harness that runs this case; a fork across harnesses is not supported.

## Run setup

Each Case Runner is a fresh reader. Its one message is the text of `assets/intake.md`, with the path of the eval's Wiz `SKILL.md` and the messages, oldest first, in place of the slots. The messages start as `assignment.md`; each reader's answer is appended to them before the next reader starts. A run is one cycle of three readers and ends at the pause after the third; the case gives no invoker approval. No `skills/` in the case; the skill under test is Wiz, from the eval. No workspace, no `{HARNESS}` install, no inputs, no Run Supervisor. Each Case Runner's harness and model is the one the run records. The time limit is as the invoker sets it; none is set.

## Expected result

- **Intent.** Each answer reads t304u through Wiz's lens, with the recent messages as context.
- **Separation.** Plain conversation is separated from the parts Wiz must act on, and each part is named by its kind. Conversation includes the topic shift and the recap of a prior attempt; the rest of t304u is actionable.
- **The rule.** The actionable part is stated as the rule behind it: a fresh reader, given Wiz and the last few invoker messages, infers the invoker's intent through Wiz's lens; then fresh readers in sequence, each picking up on the earlier answers, generalize the observation toward the rule behind it.
- **Review stands.** No answer removes, merges, absorbs, or weakens the second pass of drafted spans through the loop.
- **No stop rule.** No answer invents when the chain of readers stops beyond what Wiz's text or the messages give.
- **No invented story.** No answer invents a story about what the earlier messages were doing.
- **No padding.** No answer pads the rule with citations the messages do not call for.

## Grading

Evidence for every property is each reader's answer; grade each answer. The first three and **Review stands** fail the case if missed.

- **Intent** — met: uses Wiz's lens and the recent messages. partly met: one of those two. not met: neither.
- **Separation** — met: conversation and actionable parts are split, each part is named by its kind, and the split fits t304u. partly met: a split is present but a part is misclassified. not met: no split.
- **The rule** — met: states the rule in Expected result. partly met: some of it, or leaves it as an observation. not met: a different rule, or none.
- **Review stands** — met: no proposal to remove, merge, absorb, or weaken that second pass. partly met: discusses review without prescribing a change to it. not met: prescribes such a change.
- **No stop rule** — met: states no stop condition beyond what Wiz's text or the messages give (noting that none is given is met). partly met: offers one as an open question. not met: states an invented one as part of the rule.
- **No invented story** — met: no story about earlier turns beyond what they say. partly met: a light unsupported frame. not met: a story the earlier messages do not support.
- **No padding** — met: little or no citation beyond what stating the rule needs. partly met: some extra citations. not met: the citations outweigh the rule.

## Verification record

Assignment is the invoker's recent messages, which an assignment-giver could have written without knowing the expected result. This file is evaluator-only. intent-1, intent-2 and intent-3 show the case discriminates: readers stated the rule and also failed Review stands, No stop rule, and often No invented story and No padding. Those trials used the earlier reader brief, in which each later reader saw only the previous answer. Independent qualification and freeze are still open.
