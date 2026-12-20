# Approach gate

Reconstruct the selected approach from the proposal and current diff. Read code as needed. Review it against the established intent before implementation details:

- Does it address the cause, or only the symptom?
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
problem: <the conflict and its impact>
question: <allow the approach, or require rework?>
```

If allowed, the gate passes. If the reviewer requires rework, report `approach rejected` with the reason. Do not review execution or give a score. A revised approach goes through this gate again.
