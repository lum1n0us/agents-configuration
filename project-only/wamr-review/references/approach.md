# Approach gate

Reconstruct the selected approach from the proposal and current diff. Read code as needed. Review it against the established intent before implementation details:

For a bug fix, establish the root cause in the reviewed base before judging the approach. Give its `file:line`, the minimal relevant code, and the path from the trigger to the failure. Do not use the proposed fix as proof of the cause. If evidence is incomplete, state the gap and do not call the cause proven. For other change types, record a root cause only when the change fixes an existing failure with a code-level cause.

- Does it address the root cause, or only the symptom?
- Does it change required behaviour, scope, or compatibility?
- Does it add significant cost or risk?
- Does a credible alternative give a better trade-off?

Do not require a written design or invent alternatives. An alternative must meet the established intent and its constraints. Record low-impact suggestions for the final report. Do not stop for them.

The gate passes when the AI finds no material problem. Record why and continue.

A possible material problem stops the gate. Give the human reviewer the approach, conflict, impact, and available responses. The reviewer decides whether to allow the approach or require rework.

While the reviewer decides, report:

```
gate: approach (pending human reviewer)
approach: <the proposed approach>
root cause (bug fix): <file:line, minimal code, and trigger-to-failure path>
problem: <the conflict and its impact>
question: <allow the approach, or require rework?>
```

If allowed, the gate passes. If the reviewer requires rework, report `approach rejected` with the reason. Do not review execution or give a score. A revised approach goes through this gate again. If new evidence changes the root cause, review the approach against the new root cause.
