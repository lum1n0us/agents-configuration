# Intent gate

Before review, record:

- **Problem:** the failure, gap, or need that the change addresses.
- **Required behaviour:** the observable result that must hold.
- **Purpose:** bug fix, feature, test, CI, documentation, refactor, or a mix.
- **Scope:** intended work and explicit exclusions.
- **Evidence:** the source of each claim.

Purpose is not the artifact type. A test change still has an observable goal. A refactor preserves existing behaviour.

Read the PR description and linked issue first, then commits. A diff, commit message, or test can support an inference. None proves the author's intent.

An explicit, unambiguous statement in the PR description or issue establishes intent. Do not ask the author to repeat it.

For an inference, write one concrete sentence and mark it `inferred`. For example: "This change moves X from A to B."

Ask the author or a human reviewer to confirm that sentence or state the actual intent. Generic approval, agreement that the code does this, or silence is not confirmation. An AI cannot confirm its own inference.

Record the confirmer and source. If a human changes the intent or scope, update the record.

The gate passes when intent is explicit and unambiguous, or a human confirms the inferred intent. While it is pending, report:

```
gate: intent (pending)
inferred intent: <problem and required behaviour>
question: <ask for confirmation or the actual intent>
```

You may read code to state an inference. Do not review the approach or execution.
