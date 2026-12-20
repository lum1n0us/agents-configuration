# Re-review after an author update

After the author updates a reviewed PR, compare the new and old heads. Start at the earliest affected gate:

- Intent or scope changed: load `references/intent.md`. After it passes, load `references/approach.md` and review the existing approach against the new intent.
- Root cause changed: load `references/approach.md` and review the approach against the new root cause.
- Approach changed: load `references/approach.md`. After it passes, continue to execution.
- Neither changed: load `references/execution.md` and use the delta procedure below.

For an execution delta, review only `git diff <old-head>..<new-head>`. Line numbers can move. Find earlier defects by file and defect signature.

Classify each earlier finding as `fixed`, `partial`, `unchanged`, `regressed`, or `new`. A `fixed` finding needs code evidence: a new guard, a reachability change, or a test that covers it. The author's claim is not enough.

Report the status as `F1 fixed · F2 partial · F3 unchanged (evidence: ...) · F4 new`.

Review the changed hunks and their call sites on the same five axes. If a commit exceeds the finding's scope, send it through its earliest affected gate.

If the delta exceeds 40% of the original change, use a full execution review. Keep the gate selected above.

Move the score only on new evidence and carry unresolved findings forward. A new commit does not resolve a finding by overwriting its old line.

If the author's evidence refutes a finding, mark it `rejected` and stop raising it. Without evidence, "later" leaves it `unchanged`. Send a disagreement about a material problem to the human reviewer.
