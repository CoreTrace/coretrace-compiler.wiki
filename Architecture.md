# Architecture

CoreTrace Compiler is structured as a thin CLI layer over a reusable compilation library.
The design goal is fidelity to Clang driver behavior while allowing controlled in-process interception for instrumentation.

## High-level components

| Component | Location | Responsibility |
|----------|----------|----------------|
| CLI parsing | `src/cli/` | Parse `--help`, `--version`, `--instrument`, `--in-mem`, `--`; forward the rest |
| Compile orchestration | `src/compilerlib/compiler.cpp` | Build args, create driver, execute jobs |
| Toolchain resolution | `src/compilerlib/toolchain.cpp` | Resolve clang path, resource dir, sysroot, C++ mode |
| Instrumentation passes | `src/compilerlib/instrumentation/` | Transform LLVM modules |
| Frontend customization | `src/compilerlib/frontend/` | `OptNoneAction` wrapper |
| Runtime library | `src/runtime/` | Implement `__ct_*` runtime hooks |
| Runtime ABI | `include/coretrace/runtime_abi.h` | The single declaration of the compiler↔runtime contract |
| Windows platform layer | `src/runtime/windows/` | Alloc, backtrace, env and vtable on Windows |

## Execution model

### 1. Input normalization and config extraction

`ArgBuilder`:
- extracts runtime config from `--ct-*` flags,
- normalizes `-o=` / `-x=` syntax,
- resolves toolchain and injects `-resource-dir`/`-isysroot` when needed,
- appends runtime library and platform link flags for instrumented link jobs.

### 2. Driver compilation graph

`DriverSession` builds a Clang `Compilation`, then CoreTrace splits jobs into:
- `cc1` jobs
- non-`cc1` jobs (assembler/linker/etc.)

### 3. Path selection

- Fast path: non-instrumented `ToFile` and no `--ct-optnone`
  - delegates directly to `Driver::ExecuteCompilation`.
- Managed path: instrumentation, `ToMemory`, or optnone injection
  - runs `cc1` jobs in-process (`Cc1Runner`),
  - runs non-`cc1` jobs via `Linker`.

## Why this architecture

- Driver fidelity: still uses Clang driver for job planning and most execution decisions.
- Controlled interception: only `cc1` is intercepted when needed.
- Separation of concerns:
  - toolchain detection is isolated,
  - argument shaping is centralized,
  - runtime behavior is configured through explicit globals/env.

## Key internal structures

| Type | Purpose |
|------|---------|
| `CompileContext` | Per-invocation state container |
| `RuntimeConfig` | Parsed `--ct-*` behavior flags |
| `DriverConfig` | Resolved toolchain settings |
| `JobPlan` | Split of `cc1` vs other driver jobs |

## Build targets

| Target | Type | Notes |
|--------|------|-------|
| `cc` | executable | CLI binary |
| `compilerlib_static` | static lib | recommended embedding target |
| `compilerlib_shared` | shared lib | optional embedding target |
| `ct_instrument_runtime` | static lib | linked into instrumented outputs; not built with `-DCORETRACE_COMPILER_BUILD_RUNTIME=OFF` |

## The compiler/runtime boundary

The passes never spell a runtime symbol by hand. `include/coretrace/runtime_abi.h` declares every
entry point once; the passes read the name and the LLVM function type from it, and the runtime
includes it before defining them. A definition that drifts from its prototype is a compile error,
and a prototype without a definition is a link error of the runtime's own tests. See
[[Runtime Library]].

This is what makes the runtime splittable: allocation, the GC scan, vtable handling and
environment reading each live in their own translation unit, with a Windows variant swapped in by
CMake, without any of them being able to drift from what the compiler emits.

## Platform coverage

| Platform | Compiler | Runtime |
|---|---|---|
| Linux | yes | yes |
| macOS | yes | yes, plus Objective-C tracking ([[Objective-C Support]]) |
| Windows | yes | yes, with a platform layer ([[Windows Support]]) |

LLVM 16 to 20 are supported; CI additionally builds `compilerlib` and `cc` against LLVM 16.
