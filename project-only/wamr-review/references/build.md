# build.md — build system changes

Read when the diff touches `CMakeLists.txt`, `*.cmake`, `build-scripts/`, `core/config.h`, or the build part of `product-mini/platforms/**`.

## Impact delta

| Delta | Meaning |
|---|---|
| None | Variable rename or comment |
| Bounded | Same build graph, same artifacts |
| Extended | New option, off by default |
| Changed | Default build or its artifacts change |

## Correctness

- Every supported platform × feature combination still configures and builds. Verify the default configuration plus the one this change touches.
- A new switch is declared twice: an option in `build-scripts/config_common.cmake`, a macro in `core/config.h`; default `0`, enabled only at the product entry point.
- Test with `#if <MACRO> != 0`, never `#ifdef`.
- Do not raise the floor silently: `cmake_minimum_required`, the LLVM version, the SDK version. Raising it needs an explicit check and a clear error. Vendored CMake files may need `CMAKE_POLICY_VERSION_MINIMUM`.
- Target names, output paths and install rules still serve downstream packaging.

## Readability & simplicity

- Option names match the neighborhood (`WAMR_BUILD_*`, same case, same prefix).
- Variable scope is clear; do not mutate a parent cache variable from a subdirectory.
- Do not add a second switch mechanism beside the existing one.

## Architecture

- Option ownership: common in `config_common.cmake`, product differences in `product-mini/platforms/*`; platform differences in per-platform directories, not `if(OS)` piles in shared CMake.
- Source registration follows the module: `file(GLOB ...)` plus `list(REMOVE_ITEM ...)`, or an explicit list. A new file either falls into the glob or is listed.
- `core/iwasm/include/*.h` enters the installed header list automatically; confirm that still holds if install rules change.
- CI and local builds use the same entry point.

## Security

- External downloads are pinned to a tag or commit and verified when a hash is available.
- No `FetchContent` / `ExternalProject` from an unpinned source.
- No credentials in build scripts, no full environment dump in logs.

## Performance

Build time, artifact size and parallelism did not regress; configure-time checks do no network or large-file work.
