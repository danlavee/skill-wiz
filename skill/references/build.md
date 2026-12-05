# Build

Enter here with a need and no skill, with a package that must change for a
reason other than a diagnosed fault, or to establish the structural validity a
later step requires — a fault never enters here.
Produces a structurally valid package with a workable workflow; the successor is
`evaluation-design.md`. Structural validity is workflow hygiene, never evidence
that the skill works.

## Define the skill work

Inspect authoritative sources and formulate a decision-ready skill-work definition before requesting input. This is Wiz's current model of the requested work, not an approval or authority object. Record the desired outcome, activation boundary, inputs, outputs, constraints, fragile decisions, governed-state currency where observable, target runtime, package location, cases location, evals location, and required resources. Those locations are the `skill/`, `cases/`, and `evals/` roots named in `skill-dev.md`. Keep design inputs outside cases and evals, and evaluation material outside the package: cases and their resources live at the cases location; evals and grade tables live at the evals location; both carry no read trigger for an agent running the skill.

The activation boundary is the condition separating callers who need the skill from those who do not, stated in the caller's language. The skill's own methods, internals, and role vocabulary do not appear in it, and the description renders that condition and nothing else.

Identify the intended decisions and non-waivable gates. Recommend resolutions from available evidence. The skill-work definition does not establish or extend authority; ask the User only for unresolved intent, authority, or consequential preference.

## Design the workflow

Write the skill's recipe as ordered steps, in the order a run takes them. A step may be a bullet, a section, or a pointer to a file that holds it, whichever its depth needs. Whatever its size, a step states what it takes in, what it does, what it produces, and the condition that ends it, so a run never chooses its own order and never needs an input no earlier step or the invoker supplies. A rule that applies to one step, whether about behavior, interaction, or delegation, belongs to that step, in its text or its file. A step that hands work to a worker states what it hands over and what the worker may read.

## What SKILL.md holds

`SKILL.md` holds what must be in context throughout a run: the entry, the workflow at the depth it can carry, the rules that hold at every step, and the core content of the skill, even where that content is not a step. Those rules cover behavior and interaction (when the skill converses and when it acts, when it asks the invoker, which decisions it never takes alone) and delegation (how a brief and a role are written, and that a dispatched agent's permitted resources are exactly what its assignment requires). What only one step needs belongs to that step or its file. A step's own rule adds to a skill-wide rule and never contradicts it.

## Keep the core portable and target-native

Keep skill instructions true under substitution of the hosting runtime. Isolate every proposition that fails that test in a replaceable adapter.

Skill Wiz's roles and evaluation vocabulary are process language and stay out of target skills. Every actor, term, or concept a target skill introduces must trace to established target requirements or an authoritative target source, verified before the replacement is applied; unprovenanced target vocabulary is a hard contamination failure. When the target lacks a required term, investigate authoritative target sources and recommend a target-native resolution. Ask the User only when evidence cannot resolve a consequential choice.

Keep Skill Wiz itself instruction-only. Permit a target skill to include executable resources only when established target requirements demand deterministic execution that instructions cannot reliably provide.

## Compose the package

Use the smallest package allowed by the target runtime:

The package is the `skill/` root of the skill-dev tree named in `skill-dev.md`.

```text
skill-name/
|-- SKILL.md
|-- references/
|-- assets/
`-- executable-resources/
```

Create only required directories. Keep detailed methodology in directly linked references. Keep templates and output material in assets.

Give each responsibility one owner file as the core contract requires, and give each file one read trigger — the condition under which an agent must open it. A file an agent cannot tell when to read is unowned in practice.

## Validate structure

Confirm directly that:

- `SKILL.md` has parseable metadata with nonempty `name` and `description`;
- every referenced file exists and is directly linked;
- every directory and adapter has a required owner;
- no placeholder, duplicate contract, or stale runtime assumption remains;
- every step's input comes from an earlier step or the invoker, every step is reachable from the entry, and no step rule contradicts a skill-wide rule;
- every declared runtime invariant holds.

Record evidence for each result.

## Retain

Retain the skill-work definition, the workflow, the owner map, and the structural validation evidence.
