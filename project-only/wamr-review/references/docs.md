# docs.md — documentation changes

Read when the diff touches `doc/`, any `*.md`, or `samples/**/README*`.

## Impact delta

| Delta | Meaning |
|---|---|
| None | Wording only |
| Bounded | Same fact, clearer statement |
| Extended | New section or new document |
| Changed | Corrects text that no longer matches behavior |

## Correctness — every fact in the text maps to code

- Commands work as written: paths, flags, defaults and platform names match the tree.
- API names, signatures and return semantics match `wasm_export.h` / `wasm_c_api.h`.
- Samples point at files that exist in `samples/` and compile, not hand-written fragments.
- Version numbers, CMake options and macro names exist in `build-scripts/config_common.cmake` or `core/config.h`.
- Links resolve, screenshots match current output, cross-references do not point at renamed sections.
- A behavior change updates its docs; a doc-only change says why behavior did not change.

## Readability & simplicity

- One topic per paragraph; steps imperative, one action each; the warning comes before the step it applies to.
- One term per thing, matching the code; no synonym rotation, no Chinese/English alternation.
- No marketing adjectives, no "simply", no "just".
- Long documents carry a table of contents and a structure that can be skimmed.

## Architecture

- Right place: user-facing docs in `doc/`, maintainer notes where their subject lives (e.g. `doc/security_need_to_know.md`), sample instructions in the sample's README.
- No second source of truth: merge duplicates and link, do not fork the same text.
- New documents join the existing index; replaced documents are deleted or marked obsolete.
- Migration, version and platform statements match `product-mini/platforms/*` as it stands.

## Security

- No host paths, internal addresses, credentials, or ticket numbers.
- An unfixed vulnerability is not written up as a copyable recipe; security wording does not contradict the threat model.

## Performance

Not applicable. Mark it skipped.
