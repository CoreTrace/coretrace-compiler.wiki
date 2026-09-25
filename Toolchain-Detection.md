# Toolchain Detection

Toolchain resolution is implemented in `src/compilerlib/toolchain.cpp` via `resolveDriverConfig()`.

## What is resolved

- `clang_path`
- `resource_dir`
- `sysroot` (macOS auto-detection when not provided)
- `force_cxx_driver`

## Argument scan phase

Before resolving paths, arguments are scanned to detect:
- explicit `--driver-mode`
- explicit `-resource-dir`
- explicit `-isysroot` / `--sysroot`
- C++ intent from:
  - `-x c++`, `-x=c++`, `-xc++`, Objective-C++ variants
  - C++ extensions (`.cpp`, `.cc`, `.cxx`, `.C`, `.mm`, ...)
  - `-stdlib=...`, `-lstdc++`, `-lc++`

For link-only inputs (`.o/.a/.obj/.lib`) without source files, the resolver can inspect object/archive symbols to infer C++ mode.

## Resolution order

### Clang executable

Search order is:
1. `CT_CLANG` environment variable (must exist)
2. `CT_LLVM_BIN_DIR` (compile definition) with `clang-<major>`, then `clang`, then `clang++`
3. `CT_CLANG_EXECUTABLE` (compile definition)
4. PATH lookup: `clang-<major>`, then `clang`, then `clang++`

### Resource directory

When not explicitly provided by user args:
1. `CT_CLANG_RESOURCE_DIR` environment variable (must exist)
2. `clang::driver::Driver::GetResourcesPath(clang_path)`
3. `CLANG_RESOURCE_DIR` compile definition fallback

### Sysroot (macOS)

When the user did not provide one, `xcrun --show-sdk-path` is used and passed as
`-isysroot <sdk>`.

**The SDK path is computed once per process.** Spawning `xcrun` is by far the most expensive step
of driver configuration and the SDK does not move while the process runs, so the answer is
cached. This matters when `compilerlib` is embedded and `compile()` is called in a loop.

The clang path is deliberately **not** cached: it honours `CT_CLANG`, which a library user may
change between calls, and probing it only costs a few `stat` calls.

## C++ driver override rule

If user already passed `--driver-mode`, auto-forcing is disabled to preserve explicit intent.

## Environment overrides

| Variable | Effect |
|---|---|
| `CT_CLANG` | The clang executable to drive; checked first, must exist |
| `CT_CLANG_RESOURCE_DIR` | The clang resource directory; checked first, must exist |
| `CT_RUNTIME_LIB_DIR` | Directory holding both runtime archives, for `--instrument` (see [[API Reference]]) |

---

## Failure cases

Typical resolver failures:
- `unable to find clang executable in PATH`
- object/archive inspection failure during link-only C++ inference

See [[Troubleshooting]] for practical fixes.
