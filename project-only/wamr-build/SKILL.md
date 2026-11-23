---
name: wamr-build
description: Use when building WAMR components (wamrc, iwasm, libiwasm) - clean builds in devcontainer with fail-fast and logging
---

# WAMR Build

## Usage

```
wamr-build [targets...]     # targets: wamrc iwasm (default: both)
```

- `wamrc` → `wamr-compiler/`
- `iwasm` + `libiwasm` → `product-mini/platforms/linux/`

## Rules

1. **Devcontainer**: Run each command block below inside the devcontainer as one invocation: `devcontainer exec --workspace-folder=<repo root> -- bash -c "<block>"`. Logs live in the repo, which is bind-mounted, so `tee` runs inside the container too. Before each target, check with `devcontainer exec --workspace-folder=<repo root> -- echo "test"`. If the check fails, run `devcontainer up --workspace-folder=<repo root>` once and check again. If it still fails, STOP and report. Never fall back to the host.
2. **Clean**: Remove and recreate `build/` as a separate step before configure, so `tee` can open its file and no stale CMake cache is reused.
3. **Logging**: Logs go into the target's `build/` directory (`wamr-compiler/build/` or `product-mini/platforms/linux/build/`). Run every pipeline under `set -o pipefail`, so the exit code is the command's, not `tee`'s.
4. **Fail-fast**: On the first non-zero exit, STOP and report the log path.
5. **LLVM**: `wamrc` always needs LLVM. `iwasm` needs it only when the options enable LLVM JIT (`WAMR_BUILD_JIT=1`). Pick the LLVM install in this order, and pass it as `-DLLVM_DIR=<dir>/lib/cmake/llvm`:
   1. `<repo root>/core/deps/llvm/build/`
   2. `/opt/llvm/`

   Use the first one whose `lib/cmake/llvm` exists. If neither exists, STOP and report. Do not search other locations.

## Build wamrc

```bash
set -o pipefail
cd wamr-compiler
for d in "$PWD/../core/deps/llvm/build" /opt/llvm; do
  [ -d "$d/lib/cmake/llvm" ] && LLVM_ROOT=$d && break
done
[ -n "$LLVM_ROOT" ] || { echo "LLVM not found"; exit 1; }
rm -rf build && mkdir build
cmake -S . -B build -DLLVM_DIR="$LLVM_ROOT/lib/cmake/llvm" [OPTIONS] 2>&1 | tee build/wamrc_configure.log
cmake --build build 2>&1 | tee build/wamrc_build.log
build/wamrc --version
```

## Build iwasm + libiwasm

```bash
set -o pipefail
cd product-mini/platforms/linux
# LLVM JIT only: add -DLLVM_DIR="$LLVM_ROOT/lib/cmake/llvm", with LLVM_ROOT chosen as in "Build wamrc"
# (path of core/deps/llvm/build from here: "$PWD/../../../core/deps/llvm/build")
rm -rf build && mkdir build
cmake -S . -B build [OPTIONS] 2>&1 | tee build/iwasm_configure.log
cmake --build build 2>&1 | tee build/iwasm_build.log
ls build/iwasm build/libiwasm.*
```

## Options

CMake options go after `cmake -S . -B build`, not after `cmake --build`:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DWAMR_BUILD_GC=1
```
