---
name: wamr-review
description: Review WAMR changes — a pull request, branch, commit range, or working tree — on five axes (correctness, readability & simplicity, architecture, security, performance), with per-artifact checklists for code, docs, build system and CI, a background pass before any judgement, delta re-review after the author updates, and a 0-10 mergeable score. Use for a first review or a follow-up round.
---

# WAMR Review

Five axes judge the change. The artifact type selects the material. The score says whether it can merge.

## Usage

```
wamr-review <base>..<head>                       # first review
wamr-review --since <old-head> <base>..<head>    # re-review
```

Default range `upstream/main...HEAD`. Read the diff, then the functions around it. Judge the change, not the file.

## Background

Establish what this PR is before judging anything. If these facts do not hold, do not start the axis passes.

**Intent** — title, then description, then the linked issue. If still unclear, infer from the diff and write it as "this PR moves X from A to B", marked `inferred`. Ask in a review comment instead of guessing; do not both assume an intent and judge against it in the same round. Output one sentence: the behavior that must hold. Correctness is measured against it.

**Provenance** — the base is `git merge-base`. Compare with `git show <base>:<file>` or blame the line. A defect already at base is `pre-existing`: it stays out of this PR's blast radius and out of the score, at most a note.

**Scope** — record only: unrelated hunks, work by others reverted, formatting or refactor mixed in, more than 400 changed lines. These go to `notes:` and cost no points. One exception: if the smuggled part changes behavior, it is an ordinary finding on its axis.

**Blast radius** — the dependencies this change can alter or break. The only test is whether you can enumerate and count them; if you cannot, the radius is unknown (caps at 6).

- code: callers (who depends on it, and on which conventions) + callees (what it depends on, and what it now assumes of them: locking, ownership, NULL and zero tolerance, size semantics) + build combinations (platform × macro) + export API users + data lifetime stages.
- build: configuration matrix, product entry points, install and packaging targets.
- ci: required checks, triggers, cache keys, permission surface.
- docs: not applicable. Instead check fact propagation — which code or sample each command, flag and path maps to, and whether a second copy exists.

**Verification** — evidence comes mainly from CI.

1. `gh pr view <n> --json statusCheckRollup`.
2. A fork PR may run CI in the fork: take `headRepositoryOwner` / `headRepository`, `git remote add` that fork, then `gh run list -R <owner>/<repo> --commit <sha>`.
3. Read the coverage: which platforms and feature sets, which suites, whether it reaches the changed path.

- V2 — evidence covering the changed path, from CI or your own rerun. V1 — command and scope stated, not rerun or not covering. V0 — a claim only.
- CI is reference, not a gate: absent or red CI is no veto, green CI is no exemption. It sets the evidence level, and the level goes in the report.
- Before rerunning, confirm `git rev-parse HEAD` is the reviewed ref and `git status --short` is empty. If unsure the tests guard the change, invert one condition and rerun.

## Axes and material

| Axis | Question |
|---|---|
| correctness | Does it do what it claims, and can it corrupt state |
| readability & simplicity | Can someone else read it without the author |
| architecture | Does it sit where it belongs, following existing patterns |
| security | Is untrusted input treated as untrusted |
| performance | Does it do more work on a hot path |

The artifact type selects the material. Load only what the diff touches.

| Type | Paths | Material |
|---|---|---|
| code | `.c` / `.h` under `core/`, `product-mini/`, `samples/`, `tests/` | `references/code.md` |
| docs | `doc/`, any `*.md`, `samples/**/README*` | `references/docs.md` |
| build | `CMakeLists.txt`, `*.cmake`, `build-scripts/`, `core/config.h` | `references/build.md` |
| ci | `.github/workflows/`, `.github/actions/` | `references/ci.md` |

A mixed PR loads several, each only on the axes it touches. Mark untouched axes skipped in the report. The impact delta (None / Bounded / Extended / Changed) is defined at the top of each material file.

## Workflow

### A. First review

```
background → axis passes (parallel) → refute → merge and score
```

1. Finish the background facts; classify type and size; list the axes to run.
2. One subagent per axis. Give it the relevant hunks, the matching section of its material file, and the background conclusions. It reads only its own material.
3. Refute: check each finding against callers, existing guards, and reachability. The outcome is kept, refuted, or uncertain.
4. Merge: dedupe by `(file:line, axis)`, drop refuted ones, order by leverage — correctness and security first, structure last. Number findings `F1..Fn` now; the numbers anchor the next round.

Without subagents, run the axes serially as correctness → security → architecture → readability → performance, and keep the refute step as a self-check.

### B. Re-review after the author updates

1. Take the delta only: `git diff <old-head>..<new-head>`. Line numbers drift; relocate by anchor (file plus defect signature), not by the old lines.
2. Classify each prior finding: `fixed`, `partial`, `unchanged`, `regressed`, or new. `fixed` needs code evidence — a guard exists, reachability changed, a test covers it — not the author's claim.
3. Review the delta itself with the same five axes, limited to the changed hunks and their call sites.
4. Check for creep: commits beyond the finding's scope get a first review.
5. If the delta exceeds 40% of the original, fall back to a full review instead of calling it incremental.
6. Move the score only on evidence. Unresolved findings carry over; a new commit must not hide them by overwriting the old lines.

When you and the author disagree: if their evidence cannot be refuted, mark `rejected` and stop raising it. "Later", without evidence, counts as `unchanged`.

## Output

```
type: code   ref: <sha>   range: <base>..<head>
axes: correctness 2 · readability 0 · architecture 1 · security skipped (no boundary change) · performance 0
verify: V2 (ci@<sha>: linux/x86_64 debug + unit, covers changed path) · delta: Changed
notes: mixed scope — 3 unrelated hunks in core/iwasm/common/wasm_runtime_common.c
```

A re-review adds `round: 2  delta: <old>..<new> @ <sha>` and a status line: `F1 fixed · F2 partial · F3 unchanged (evidence: ...) · F4 new`.

Findings, ordered by leverage:

```
file:line — problem
  evidence: trigger input + code path
  provenance: introduced | pre-existing
  blast radius: <callers / configs / platforms / duplicate facts>
  smallest fix
```

## Score

Start at 10 and only lower, never average.

| Score | Meaning |
|---|---|
| 10 | Mergeable; human review adds nothing |
| 8-9 | Low risk, small surface, tested; a maintainer skims |
| 6-7 | Moderate: common path, but local and covered |
| 4-5 | Needs a careful pass: shared struct, locking, loader, thin tests |
| 2-3 | High risk: trust boundary, concurrency, lifetime, unknown blast radius |
| 0-1 | Do not merge: blocking defect, or not assessable |

Caps: any blocker → at most 2; unfixed security finding → at most 4; a `Changed` delta with only V0 evidence → at most 5; unknown blast radius → at most 6; a required axis not run → at most 5. Scope notes and absent CI cost nothing.

End with only this line:

```
Score: 7/10 — <delta, blast radius, top risk; what would raise it>.
```

## Calibration

- Facts over preference. Style follows CONTRIBUTING and the neighboring code.
- Do not soften, and do not block on taste: if overall health improves, score it that way.
- Quantify: affected path, trigger frequency, consequence.
- Do not accept "clean it up later"; require an issue if this PR will not fix it.
- Defer when the author has more context and argues with evidence. Review the code, not the person.
- Zero findings is a valid result. Do not invent one.

## References

- `CONTRIBUTING.md` — PR rules and code conventions
- `doc/security_need_to_know.md` — trust boundaries
- `doc/build_wamr.md` — build and feature flags
- `product-mini/platforms/*` — strictest version floors
- `tests/unit`, `tests/wamr-test-suites` — verification entry points
