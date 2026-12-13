# AI & Agent Lessons Learned (C)

This page records what we learned about working with AI and autonomous coding agents while building **Learn C** (`sumoward/learn-c`, Day 2 of the language-a-day series).

## How AI & Agents Interacted with C

- **The compiler alone is not enough — sanitizers are the agent's safety net:** C happily compiles code with subtle out-of-bounds reads, unaligned pointer casts, use-after-free bugs, and undefined behavior. Wiring **AddressSanitizer (ASan)**, **UndefinedBehaviorSanitizer (UBSan)**, **Valgrind**, and strict flags (`-std=c11 -Wall -Wextra -Werror`) directly into `Makefile` targets turned silent memory bugs into immediate, concrete diagnostics the agent could verify against.
- **Randomized property testing beats hand-picked unit tests:** Writing a 15,000-operation randomized allocator stress test (`tests/test_arena.c`) gave the agent far higher confidence in block splitting, free-list coalescing, and in-place `arena_realloc` than a handful of static test cases ever could.
- **Cross-compiler and cross-OS CI catches blind spots:** Running a 5-job GitHub Actions matrix (GCC, Clang, macOS, ASan/UBSan, Valgrind) verified portability beyond the agent's local Linux VM, catching any compiler-specific warnings or macOS header/alignment differences automatically.

## What Happened During the Build & Review Loop

- **Clean single-PR landing (PR #1):** The arena allocator, terminal heap visualizer (`make demo`), 10 guided lessons (explicitly contrasting C's manual memory model with JavaScript, Java, Python, and Ruby), and test suite were built and verified locally before pushing. All five CI jobs and Devin Review passed with zero findings.
- **Local vs. CI verification boundary:** Because the agent runs on Linux, macOS behavior was verified via GitHub Actions CI rather than run locally — a useful reminder to always note which environments were verified directly vs. via CI.

## Practical Takeaways

- **Always give C agents a sanitizer + fuzzer harness first:** When asking an AI agent to write systems code in C, require `-Wall -Wextra -Werror`, ASan/UBSan, Valgrind, and a randomized stress test as part of the definition of done.
- **Make invisible state visible:** Low-level C code is hard to review by eye. Building a live terminal heap visualizer (`make demo`) turned abstract pointer arithmetic and coalescing into something both humans and agents can inspect at a glance.
- **Anchor lessons to languages you already know:** Framing C concepts (stack vs. heap, pointers, manual lifetimes, undefined behavior) directly against JS/Java/Python/Ruby makes AI-authored learning material dramatically faster to absorb.
