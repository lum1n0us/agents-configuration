# ci.md — CI changes

Read when the diff touches `.github/workflows/`, `.github/actions/`, or CI scripts.

## Impact delta

| Delta | Meaning |
|---|---|
| None | Comment or rename |
| Bounded | Steps inside the same jobs |
| Extended | New optional job |
| Changed | Gates, triggers or the coverage matrix change |

## Correctness

- The matrix still covers supported platforms and key feature sets; a removed combination has a reason.
- Gate semantics unchanged: required does not quietly become advisory, or the reverse.
- A job runs what it claims — no `|| true` swallowing a failure, no suite that passes when the binary is missing.
- A cache miss cannot fake green: keys match the inputs, test results are not cached.
- `on:` still fires on the events it must cover.

## Readability & simplicity

- Job and step names state intent; no `Run command`.
- One job, one purpose; no copy-pasted inline script.

## Architecture

- Reuse the existing composite action or reusable workflow instead of copying and editing one.
- CI and the local build script share one entry point, so a developer can reproduce what CI ran.
- New jobs follow the existing matrix and use explicit `needs:`.

## Security

- `permissions:` at least privilege, never a blanket write.
- Never check out and execute fork code under `pull_request_target`.
- Third-party actions pinned to a SHA, not `@master`.
- Fork PRs get no secrets; a job needing secrets does not run untrusted code.
- Downloaded artifacts are verified.

## Performance

Total runtime, cache hit rate, duplicated builds; a new job must not lengthen the required path for nothing.
