# Contributing

## Commit convention

Conventional Commits are enforced in CI via `scripts/ci/commit_checker.py`.

Format:

```text
<type>(<scope>)?: <subject>
```

Rules:
- allowed types: `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `ci`, `build`, `style`, `revert`, `test`
- subject max length: 72 chars

## Local developer setup

```bash
./scripts/setup-dev.sh
```

This script creates `.venv-pre-commit` and installs the `commit-msg` hook.

## Formatting

- Style file: `.clang-format`
- Local commands:

```bash
./scripts/format.sh
./scripts/format-check.sh
```

CMake shortcuts (top-level build only):

```bash
cmake --build build --target format
cmake --build build --target format-check
```

CI currently installs `clang-format-19` in `.github/workflows/clang-format.yml`.

## Test workflow

### Compiler functional scripts

```bash
bash test/scripts/macos_compile.sh
bash test/scripts/linux_compile.sh
```

### Python smoke/integration scripts

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install git+https://github.com/CoreTrace/coretrace-testkit.git
python test/examples/test_smoke.py
python test/examples/test_help_smoke.py
python test/examples/test_extern_project.py
python test/examples/test_install_layout.py
```

### Unit tests and runtime fixtures

```bash
ctest --test-dir build --output-on-failure   # GoogleTest suites
bash test/run_autofree_tests.sh              # auto-free fixtures
bash test/run_runtime_tests.sh               # alloc, new/delete, shadow, bounds, vtable fixtures
```

See [[Testing and Validation]].

### Docker Linux validation

```bash
docker build -f test/docker/Dockerfile .
```

## CI workflows

- `build.yml` — four jobs:
  - `build` on `ubuntu-latest` and `macos-latest`: full build, unit tests, Python smoke tests,
    runtime fixture suites and multi-arch Docker tests
  - `build-without-runtime`: proves `compilerlib`, `cc` and the compilerlib unit tests still
    build with `CORETRACE_COMPILER_BUILD_RUNTIME=OFF`
  - LLVM 16 build on `ubuntu-22.04`: the oldest supported LLVM
  - `build-windows` on `windows-2022` against a pinned LLVM 20.1.0
- `clang-format.yml` — formatting check (clang-format 17)
- `commit-check.yml` — commit message convention check on push
- `license-compliance.yml` — Apache-2.0 header integrity

## Development notes

- Prefer small, focused changes.
- Keep user-facing flags documented in [[CLI Reference]].
- **Changing a runtime hook starts in `include/coretrace/runtime_abi.h`.** The passes take every
  callee name and type from it and the runtime includes it, so a prototype edited there is
  enforced on both sides at compile and link time. Then update [[Instrumentation]] and
  [[Runtime Library]].
- A change touching Windows or Objective-C behavior should also reach [[Windows Support]] or
  [[Objective-C Support]].
- Supporting a new LLVM version means keeping the LLVM 16 job green too: 16 to 20 are supported.
