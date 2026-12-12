# Setup and Build

## Prerequisites

- **GNU Make**
- **C11 compiler** (`gcc` or `clang`)
- Zero third-party libraries (Ubuntu: `build-essential`; macOS: `xcode-select --install`)
- Optional for sanitizer/leak checks: compiler with ASan/UBSan support and **Valgrind** (Linux)

## Build & Run Commands

```sh
git clone https://github.com/sumoward/learn-c.git
cd learn-c
make          # builds build/heap-demo, all 9 lesson examples, and build/bounds
make demo     # runs the visual arena fragmentation/coalescing demo
make demos    # runs all 10 lesson example binaries
make test     # builds and runs tests/test_arena.c
```

### Strict Compiler Flags

`Makefile` compiles with `-std=c11 -Wall -Wextra -Werror` (default `CFLAGS ?= -O2 -g`).

### Sanitizers & Valgrind

```sh
make asan       # builds into build/asan with -fsanitize=address,undefined -fno-sanitize-recover=all
make valgrind   # runs valgrind --leak-check=full --show-leak-kinds=all --error-exitcode=1
make clean      # removes build/
```

## Continuous Integration

`.github/workflows/ci.yml` (**CI**) runs on every push and pull request across three jobs:
1. **Build matrix:** `make CC=<cc> all test demo demos` on `ubuntu-24.04` (`gcc` and `clang`) and `macos-15` (`clang`)
2. **ASan and UBSan:** `make CC=clang asan` on `ubuntu-24.04`
3. **Valgrind:** `make valgrind` on `ubuntu-24.04`