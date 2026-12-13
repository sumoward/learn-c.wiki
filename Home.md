Welcome to the learn-c wiki!
# Learn C: build a tiny heap — Wiki

Welcome to the documentation Wiki for **Learn C** ("Day 2 of the language-a-day series"), a **C11** project with zero third-party dependencies that builds a tiny arena heap allocator (`arena_create`, `arena_malloc`, `arena_calloc`, `arena_realloc`, `arena_free`, `arena_destroy`), a visual terminal demo (`heap_demo.c`), and 10 guided systems-programming lessons.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — exploring pointers, struct alignment, manual lifetimes, free-list coalescing, and sanitizers from raw bytes up.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Make + GCC/Clang prerequisites, building all 10 lesson binaries, ASan/UBSan (`make asan`), Valgrind (`make valgrind`), and CI matrix
- **[Topics and Structure](Topics-and-Structure)** — Block-layout & allocator flow diagram, `include/`, `src/`, `examples/`, `lessons/`, and `tests/`
- **[Learning Notes](Learning-Notes)** — All 10 guided lessons (`01-pointers.md`–`10-typed-arena.md`), what to notice in `make demo`, and teaching-allocator guarantees
- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Using ASan/UBSan, Valgrind, randomized stress tests, and multi-compiler CI as guardrails when AI agents write C

## What Was Explored Here

- Managing a single `malloc`-backed memory region partitioned into aligned blocks with metadata headers and an address-ordered free list
- Splitting large holes on `arena_malloc`, coalescing adjacent holes on `arena_free`, and growing/shrinking blocks in place with `arena_realloc`
- Verifying correctness with 15,000 randomized allocator operations in `tests/test_arena.c`, strict `-std=c11 -Wall -Wextra -Werror`, AddressSanitizer/UBSan, and Valgrind