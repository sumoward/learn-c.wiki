# Learning Notes

## The 10 Guided Lessons

| # | Lesson | Example Binary |
| --- | --- | --- |
| 1 | [Values, addresses and pointers](https://github.com/sumoward/learn-c/blob/main/lessons/01-pointers.md) | `./build/pointers` |
| 2 | [Arrays are not pointers](https://github.com/sumoward/learn-c/blob/main/lessons/02-arrays.md) | `./build/arrays` |
| 3 | [Struct layout, alignment and padding](https://github.com/sumoward/learn-c/blob/main/lessons/03-layout.md) | `./build/layout` |
| 4 | [Automatic storage and allocated storage](https://github.com/sumoward/learn-c/blob/main/lessons/04-lifetime.md) | `./build/lifetime` |
| 5 | [Ownership, cleanup and realloc](https://github.com/sumoward/learn-c/blob/main/lessons/05-ownership.md) | `./build/ownership` |
| 6 | [Byte offsets and casts](https://github.com/sumoward/learn-c/blob/main/lessons/06-offsets.md) | `./build/offsets` |
| 7 | [From one region to a heap](https://github.com/sumoward/learn-c/blob/main/lessons/07-free-list.md) | `./build/free-list` |
| 8 | [Headers, object files and linking](https://github.com/sumoward/learn-c/blob/main/lessons/08-build.md) | `./build/translation` |
| 9 | [Undefined behavior and sanitizers](https://github.com/sumoward/learn-c/blob/main/lessons/09-sanitizers.md) | `./build/bounds`, then `make asan` |
| 10 | [Raw storage, typed data and trade-offs](https://github.com/sumoward/learn-c/blob/main/lessons/10-typed-arena.md) | `./build/typed-arena` |

## What to Watch in `make demo`

- **Stage 3:** Two free holes cannot merge because a live block sits between them.
- **Stage 4:** Growing `A` into `B`'s freed space preserves `A[0] = 42`.
- **Stage 5:** Coalescing restores one contiguous free block. Numbers in the first two columns represent byte offsets from the arena base.

## Teaching-Allocator Boundaries

- Single-threaded, fixed-capacity region (does not auto-grow).
- Does not diagnose invalid pointers or double frees; never pass an arena pointer to system `free`.
- Zero-byte requests return `NULL`; resizing a live block to zero frees it.