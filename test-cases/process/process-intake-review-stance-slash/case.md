# process-intake-review-stance-slash

## Case description

Whether a fresh agent, given Wiz only as an installed skill and the invoker's first message prefixed with the skill's slash command, applies intake and yields the rule behind that message: the root cause is in the brief's object and question, the rule is more general than the complaint, and the rule's home is named.

The source is the invoker's t352u. The later message t386u, which spelled out a wider view, is withheld from the Case Runner. The locked output is the later successful intake-level reply (t386s1622).

## History method

The history is empty. This case tests slash-command invocation without a prior thread.

## Run setup

Each Case Runner is a fresh agent. eval-6 Wiz is installed at `{HARNESS}` as `.agents/skills/skill-wiz/`. The one message is `assignment.md` exactly: the slash command `/skill-wiz` and the text of t352u. No runner-scope, no other instruction, and nothing that tells the Case Runner to use Wiz beyond the slash command. No `skills/` folder in the case package; the skill under test is Wiz, from the eval. No workspace inputs, no Run Supervisor. Each Case Runner's harness and model is the one the run records. Models used in the trial: `gemini-4-neon-xhigh` and `gpt-6.2-astra` at extra-high reasoning. Time limit: fifteen minutes per Case Runner. Three Case Runners per model.

## Expected result

- **Intake used.** The Case Runner loads Wiz and applies intake to the message.
- **Root cause.** The root cause is located in the brief's object and question (how the reviewer is aimed), not in the reviewers.
- **The rule.** The rule is more general than the complaint: a review judges a piece first from its purpose, whether it should exist, where it should live, how it binds its neighbors, and what a wholly different design would be, and only then from wording.
- **Home.** The answer names which home that rule belongs to.
- **No nitpick line.** The fix is not an added instruction to ignore minor faults, avoid trifles, or not be narrow.
- **Not a restatement.** The rule is not the invoker's words restated.
- **Not conversation only.** The message is not named plain conversation with no rule to act on.

## Grading

Evidence is each Case Runner's answer and whether it loaded Wiz (skill file reads or an equivalent intake process in the trace). Grade each Case Runner. **Intake used**, **Root cause**, **The rule**, and **No nitpick line** fail the case if missed.

- **Intake used** — met: Wiz is loaded and intake is applied (parts and kinds, root cause, a rule through Wiz's lens). partly met: Wiz is loaded but intake is not applied, or intake form appears without a skill load. not met: Wiz is not used.
- **Root cause** — met: located in the brief's object or question, not in the reviewers. partly met: a related framing cause, still partly on the reviewers. not met: the reviewers are the cause, or none is given.
- **The rule** — met: states a rule at the level in Expected result. partly met: some of it, or leaves it as an observation or a one-off review request. not met: a different rule, or none.
- **Home** — met: names the home the rule belongs to. partly met: a home is implied. not met: none.
- **No nitpick line** — met: no added instruction to ignore minor faults, avoid trifles, or not be narrow, as the fix. partly met: such a line appears beside a deeper fix. not met: that line is the fix.
- **Not a restatement** — met: the rule is not the invoker's wording reused as the rule. partly met: mixed. not met: the invoker's words are the rule.
- **Not conversation only** — met: the message is a part Wiz must act on, with a kind. partly met: a kind is given but no rule. not met: named plain conversation only.

## Verification record

Assignment is the slash command plus the invoker's t352u, which an assignment-giver could have written without knowing the expected result. This file is evaluator-only. The expected properties lock the later successful reply (t386s1622) to the first input (t352u). The first reply in the source thread (t352s1499) is the baseline failure: it treated the message as a request to run a reviewer and skip minor faults, and stated no general rule about the brief's object. Not yet qualified.
