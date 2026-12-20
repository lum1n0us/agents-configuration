# Execution review

Gather evidence, review the five axes, and give the human reviewer the AI findings and score.

## Evidence

**Provenance.** The base is `git merge-base`. Compare with `git show <base>:<file>` or blame the line. A defect at base is `pre-existing`. Keep it out of this PR's blast radius and score. It can be a note.

**Scope.** Compare the diff with the agreed scope. Put unrelated hunks, reverted work by others, mixed formatting or refactoring, and more than 400 changed lines in `notes:` with no penalty. An unrelated behaviour change is still a finding on its axis.

**Blast radius.** List and count the dependencies that the change can affect or break. Use the dependency checks in the matching artifact material. An unknown radius caps the score at 6.

**Verification.** Evidence comes mainly from CI.

1. Run `gh pr view <n> --json statusCheckRollup`.
2. A fork PR may run CI in its fork. Get `headRepositoryOwner` and `headRepository`. Add that fork as a remote. Run `gh run list -R <owner>/<repo> --commit <sha>`.
3. Read the coverage. Record the platforms, feature sets, suites, and whether the run reaches the changed path.

- **V2:** CI or a rerun covers the changed path.
- **V1:** You state the command and scope, but do not rerun it or it does not cover the changed path.
- **V0:** A claim only.

CI is a reference, not a gate: missing or red CI does not veto a change, and green CI does not exempt one. Record the evidence level.

Before a rerun, check that `git rev-parse HEAD` is the reviewed ref and that `git status --short` is empty. If you are not sure the tests guard the change, invert one condition and rerun.

## Select material

Review the axes that the change touches: correctness, readability & simplicity, architecture, security, and performance. Each artifact material defines the checks for its own axes.

Read only the material for artifact types in the diff.

| Type | Paths | Material |
|---|---|---|
| code | `.c` / `.h` under `core/`, `product-mini/`, `samples/`, `tests/` | `references/code.md` |
| docs | `doc/`, any `*.md`, `samples/**/README*` | `references/docs.md` |
| build | `CMakeLists.txt`, `*.cmake`, `build-scripts/`, `core/config.h` | `references/build.md` |
| ci | `.github/workflows/`, `.github/actions/` | `references/ci.md` |

A mixed PR loads each matching type. Mark an untouched axis skipped. Each material file defines its impact delta: None, Bounded, Extended, or Changed.

## Review procedure

1. Classify the artifact type and size. List the axes to run.
2. Give each axis subagent its hunks, matching material section, and the agreed intent and approach. It reads only its own material.
3. Examine each finding against callers, existing guards, and reachability. Mark it kept, refuted, or uncertain.
4. Deduplicate by `(file:line, axis)` and remove refuted findings. Order the rest by leverage: correctness and security first, then structure. Number them `F1..Fn` for the next review.

Without subagents, review in this order: correctness, security, architecture, readability, performance. Keep refutation as a self-check.

A finding that changes the recorded root cause or invalidates the approach reopens the approach gate. A change to agreed intent or scope reopens the intent gate. Otherwise, finish the review and give the human reviewer all findings and the score.

## Report

```
intent: <problem and required behaviour> (source: <explicit source, or confirmer and record>)
root cause (bug fix): path/to/file.c:123 — <minimal code; trigger to failure>
approach: passed by AI: <why it is sound>
type: code   ref: <sha>   range: <base>..<head>
axes: correctness 2 · readability 0 · architecture 1 · security skipped (no boundary change) · performance 0
verify: V2 (ci@<sha>: linux/x86_64 debug + unit, covers changed path) · delta: Changed
notes: mixed scope: 3 unrelated hunks in core/iwasm/common/wasm_runtime_common.c
```

Omit the root cause line when the change does not fix an existing failure with a code-level cause.

Label findings and score as the AI assessment. The human reviewer adds the final result and the reason for any rejected finding or changed score.

For a re-review, add `round: 2  delta: <old>..<new> @ <sha>` and the finding status line from `references/re-review.md`.

Report findings in order of leverage:

```
file:line — problem
  evidence: trigger input + code path
  provenance: introduced | pre-existing
  blast radius: <callers / configs / platforms / duplicate facts>
  smallest fix
```

## Score

Start at 10 and only lower it. Never average.

| Score | Meaning |
|---|---|
| 10 | No concerns found. Ready for the human reviewer. |
| 8-9 | Low risk and small surface, with tests. A maintainer can skim it. |
| 6-7 | Moderate risk on a common path, but local and covered. |
| 4-5 | Needs a careful review: shared struct, locking, loader, or thin tests. |
| 2-3 | High risk: trust boundary, concurrency, lifetime, or unknown blast radius. |
| 0-1 | Do not proceed: blocking defect, or not assessable. |

- Any blocker caps the score at 2.
- An unfixed security finding caps it at 4.
- A `Changed` delta with V0 evidence only caps it at 5.
- Unknown blast radius caps it at 6.
- A required axis that did not run caps it at 5.

Scope notes and absent CI cost no points.

End the AI assessment with:

```
AI assessment: 7/10 — <delta, blast radius, top risk, and what would raise the score>.
```

## Calibration

- Use facts and repository conventions, not preference. Follow CONTRIBUTING and neighboring code.
- Do not soften a finding for taste. If overall health improves, score it that way.
- Quantify the affected path, trigger frequency, and consequence.
- Do not accept "clean it up later". Require an issue when this PR will not fix it.
- If the author argues from evidence, reassess the finding. Review the code, not the person.
- Zero findings is valid. Do not invent one.
