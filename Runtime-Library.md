# Runtime Library

Instrumented binaries link `ct_instrument_runtime` (built from `src/runtime/`). This library
implements the `__ct_*` hooks the LLVM passes insert.

## The ABI is a header, not a convention

`include/coretrace/runtime_abi.h` is the single description of the contract between instrumented
code and the runtime:

- the compiler passes take every callee name and LLVM function type from the prototypes it
  declares (`src/compilerlib/instrumentation/runtime_abi.hpp`);
- the runtime includes it before defining the entry points, so a definition that drifts from its
  prototype is a **compile** error — C-linkage functions cannot be overloaded;
- the runtime takes the address of every entry point of `CT_RUNTIME_ENTRY_POINTS`, so a prototype
  without a definition is a **link** error of the runtime's own tests.

`CT_RUNTIME_SYMBOL(sym)` names a runtime symbol as a string literal while naming its type first,
so a misspelt symbol is a compile error rather than a silent link failure.

Adding or changing a hook therefore means editing this header first; everything else follows or
fails to build.

## Module map

| File | Role |
|---|---|
| `ct_instrument_runtime.cpp` | Translation unit that pulls the runtime together |
| `ct_runtime_alloc.cpp`, `ct_runtime_alloc_internal.h` | Allocation tracking and the allocation table |
| `ct_runtime_autofree_scan.cpp` | Conservative root scan for auto-free |
| `ct_runtime_bounds.cpp` | Bounds checks, stack-object registry and violation reporting |
| `ct_runtime_trace.cpp` | Function entry/exit tracing hooks |
| `ct_runtime_vtable.cpp`, `ct_runtime_vtable_shared.{h,cpp}` | Virtual call and vtable diagnostics; the shared part is platform-independent |
| `ct_runtime_objc.cpp` | Objective-C object tracking (Apple builds only) |
| `ct_runtime_shadow.cpp` | Shadow metadata tracking |
| `ct_runtime_state.cpp` | Feature bitset |
| `ct_runtime_config.{h,cpp}` | Compile-time configuration globals |
| `ct_runtime_env.cpp` | Environment overrides |
| `ct_runtime_logging.cpp` | Logger adapters and helpers |
| `ct_runtime_backtrace.cpp` | Backtrace setup |
| `windows/` | Windows implementations of alloc, backtrace, env and vtable |

The allocation, GC scan, vtable and environment handling were split out of single large files, so
each concern now has its own translation unit and its own unit tests.

## Entry points

The authoritative list is `CT_RUNTIME_ENTRY_POINTS` in `include/coretrace/runtime_abi.h`. The
groups are:

### Tracing

`__ct_trace_enter`, and typed exit hooks `__ct_trace_exit_void`, `__ct_trace_exit_i64`,
`__ct_trace_exit_ptr`, `__ct_trace_exit_f64`, `__ct_trace_exit_unknown`.

### Allocation

`__ct_malloc`, `__ct_calloc`, `__ct_realloc`, `__ct_free`, `__ct_posix_memalign`,
`__ct_aligned_alloc`, `__ct_mmap`, `__ct_munmap`, `__ct_sbrk`, `__ct_brk`, and the C++ operators:
`__ct_new`, `__ct_new_array`, `__ct_new_nothrow`, `__ct_new_array_nothrow`, `__ct_delete`,
`__ct_delete_array`, `__ct_delete_nothrow`, `__ct_delete_array_nothrow`,
`__ct_delete_destroying`, `__ct_delete_array_destroying`.

Each allocating hook has an `*_unreachable` variant (`__ct_malloc_unreachable`,
`__ct_new_unreachable`, …) recording an allocation whose result the program never uses; the
runtime may release it at once.

### Auto-free

`__ct_autofree`, `__ct_autofree_delete`, `__ct_autofree_delete_array`, `__ct_autofree_munmap`,
`__ct_autofree_sbrk` — allocations proven unreachable at compile time, released at function exit.

### Bounds and stack objects

```c
void   __ct_check_bounds(const void* base, const void* ptr, size_t access_size,
                         const char* site, int is_write);
size_t __ct_stack_push(const void* base, size_t size, const char* site);
void   __ct_stack_pop(size_t depth);
```

`__ct_stack_push` registers a stack object for the lifetime of its frame and returns the depth
`__ct_stack_pop` restores when the frame exits, so a check can use a live stack object as a base.
See [[Instrumentation]].

### VTable

`__ct_vtable_dump(this, site, static_type)` and
`__ct_vcall_trace(this, target, site, static_type)` — Itanium ABI on POSIX, MSVC ABI on Windows.

### Objective-C

`__ct_objc_track(object, cls, site)`, in its own group
(`CT_RUNTIME_OBJC_ENTRY_POINTS`). Emitted for Apple targets only and defined only by the Apple
build, so an instrumented C program never ends up depending on libobjc. See
[[Objective-C Support]].

## Configuration model

The compiler emits every configuration global into each instrumented module (weak ODR, value 0
or 1); the runtime imports them weakly and reads them **once** at initialisation
(`CT_RUNTIME_CONFIG_GLOBALS`):

- `__ct_config_shadow`
- `__ct_config_shadow_aggressive`
- `__ct_config_bounds_no_abort`
- `__ct_config_disable_alloc`
- `__ct_config_disable_autofree`
- `__ct_config_disable_alloc_trace`
- `__ct_config_vtable_diag`

Feature state itself lives in a bitset (`ct_is_enabled`, `ct_set_enabled`, `ct_get_features`);
trace, alloc, bounds, autofree and alloc-trace are enabled by default.

### Environment overrides

`ct_runtime_env.cpp` reads, after the compile-time globals:

`CT_DISABLE_TRACE`, `CT_DISABLE_ALLOC`, `CT_EARLY_TRACE`, `CT_DISABLE_BOUNDS`,
`CT_BOUNDS_NO_ABORT`, `CT_SHADOW`, `CT_SHADOW_AGGRESSIVE`, `CT_DISABLE_AUTOFREE`,
`CT_DISABLE_ALLOC_TRACE`.

Auto-free scan variables are documented in [[Auto-Free GC]].

## Building the runtime separately

`-DCORETRACE_COMPILER_BUILD_RUNTIME=OFF` builds `compilerlib`, `cc` and the compilerlib unit
tests without the runtime and without coretrace-log: neither is fetched, built nor installed.
`--instrument` then links a runtime built elsewhere, from the directory `CT_RUNTIME_LIB_DIR`
names, and otherwise fails with `instrumentation runtime archives not found`.

This is the mode for a tool that only embeds `compilerlib` to produce LLVM IR.

## Notes

- Allocation and shadow tables use lock-protected open addressing.
- VTable diagnostics rely on platform symbol and module resolution: `dladdr`, dyld and phdr
  fallbacks on POSIX, `dbghelp` and MSVC RTTI complete-object locators on Windows.
- Diagnostics are emitted through `coretrace-logger` adapters.
