---
name: wamr-review
description: Review WAMR changes through gates for intent, approach, and execution on five axes. The AI gives findings and a score. A human reviewer decides material problems and the final result. Load only the current stage.
---

# WAMR Review

Review in three gates: intent, approach, execution.

- **AI:** establish intent, review the approach and execution, and give findings and a score.
- **Human reviewer:** confirm inferred intent, decide material problems, and decide the final result.
- **Author:** answer questions and revise the PR.

A **material problem** changes the required behaviour, scope, or compatibility, or adds significant cost or risk. The AI reports possible material problems. A human reviewer decides whether one is material. The AI sends the problem to that reviewer when it cannot decide.

## Load one stage at a time

Read only the current gate's file. A later stage waits for the current gate to pass.

1. `references/intent.md` starts a first review.
2. `references/approach.md` follows a passed intent gate.
3. `references/execution.md` follows a passed approach gate and selects the artifact material.

An author update starts with `references/re-review.md`.

A pending intent or approach gate has no execution findings or score. Report the pending gate and the input it needs.

Default range: `upstream/main...HEAD`.
