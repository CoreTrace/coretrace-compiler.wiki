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
1. `clang::driver::Driver::GetResourcesPath(clang_path)`
2. `CLANG_RESOURCE_DIR` compile definition fallback

### Sysroot (macOS)

When user did not provide one, `xcrun --show-sdk-path` is used and passed as `-isysroot <sdk>`.

## C++ driver override rule

If user already passed `--driver-mode`, auto-forcing is disabled to preserve explicit intent.

## Failure cases

Typical resolver failures:
- `unable to find clang executable in PATH`
- object/archive inspection failure during link-only C++ inference

See [[Troubleshooting]] for practical fixes.
