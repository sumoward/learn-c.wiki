# Topics and Structure

## Arena Allocator Flow

```mermaid
flowchart LR
    CALLER["Caller (heap_demo.c / examples/*.c / test_arena.c)"] -->|arena_create| REG["Fixed Backing Region (malloc)"]
    CALLER -->|arena_malloc / arena_calloc| SPLIT["First-Fit Free List & Split Block"]
    CALLER -->|arena_free| COAL["Return to Address-Ordered Free List & Coalesce Adjacent Holes"]
    CALLER -->|arena_realloc| GROW["Shrink, Grow Into Right Hole, or Allocate + Copy"]
    CALLER -->|arena_destroy| FREE["Release Backing Region"]
```

## Directory & File Breakdown

| Path | Responsibility |
| --- | --- |
| `include/arena.h` | Public C11 arena allocator header (`arena_create`, `arena_malloc`, `arena_calloc`, `arena_realloc`, `arena_free`, `arena_destroy`) |
| `src/arena.c` | Block metadata headers, first-fit allocation, block splitting, adjacent hole coalescing, and overflow-checked `arena_calloc` |
| `src/heap_demo.c` | Terminal visualization showing byte offsets, block sizes, and live vs. free holes across allocation stages |
| `lessons/01-pointers.md` – `10-typed-arena.md` | 10 progressive C memory & build lessons |
| `examples/*.c` | 10 standalone runnable C11 lesson programs (`pointers`, `arrays`, `layout`, `lifetime`, `ownership`, `offsets`, `free-list`, `translation`, `bounds`, `typed-arena`) |
| `tests/test_arena.c` | Unit + 15,000-op randomized allocator verification suite |
| `Makefile` & `.github/workflows/ci.yml` | Strict C11 build, ASan/UBSan, Valgrind, and Linux/macOS CI checks |