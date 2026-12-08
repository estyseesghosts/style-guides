---
name: c-style
description: Write and review C (.c/.h) code for Nintendo 3DS/Switch
    homebrew and portable C in this repo's style — naming, formatting,
    headers, ownership, errors, integer safety, platform boundaries.
    Use when writing, reviewing, or refactoring C code, headers, or
    build flags. Not for C++.
---

# C Style Guide

Write maintainable C for Nintendo 3DS and Switch homebrew (and portable
C modules) with ownership, bounds, state, errors, and hardware
assumptions made visible. The full rulebook is `c-style-guide.md` at
the repo root; `README.md` supplies the repo-wide review standard.

## When to use this skill

*   Writing, reviewing, or refactoring C code in `.c`/`.h` files.
*   Nintendo 3DS (devkitARM/libctru) or Switch (devkitA64/libnx) code,
    plus portable C meant to move between host, 3DS, and Switch.
*   Choosing compiler warning flags or a `.clang-format` baseline.

## When not to use this skill

*   C++ (`.cpp`, `.cc`, `.hpp`). `Language: Cpp` in `.clang-format` is
    only a formatter setting; C files still compile as C.
*   Rust or other languages — follow `README.md` plus that language's
    guide in this repo.
*   Linux-kernel style or a MISRA C compliance claim. The guide
    deliberately is neither; follow those standards when required.

## Prerequisites

*   3DS: devkitARM with libctru. Switch: devkitA64 with libnx. Start
    compiler/linker flags from the official example Makefiles, not
    from an unrelated host project.
*   Language baseline: C11 where the installed toolchain supports the
    features used; C99 is a reasonable compatibility floor. Set the
    standard explicitly (`-std=c11`, or `-std=gnu11` for a deliberate
    extension). Do not assume C17/C23, `<threads.h>`, or lock-free
    atomics work on target without checking.
*   A pinned `clang-format` version for formatting checks, and a host
    `cc`/`gcc`/`clang` for portable-module compile checks.

## Workflow

1.  Read `README.md` and `c-style-guide.md` before editing. Establish
    the contract first: callers, tests, ownership, failure behavior.
2.  Find the affected `.h`/`.c` pair. Include the module's own header
    first in its `.c` file so missing dependencies surface early.
3.  Edit to the guide's defaults (see Best practices). Keep platform
    calls behind one adapter translation unit per platform instead of
    scattering `#ifdef __3DS__` / `#ifdef __SWITCH__` through game code.
4.  Format first-party files with the pinned formatter, then verify
    with `clang-format --dry-run --Werror`. Do not run an unpinned
    formatter blindly over the repo.
5.  Compile-check portable code on the host with the guide's warning
    set, e.g. build one file with:

    ```sh
    cc -std=c11 -Wall -Wextra -Wshadow -Wundef \
       -Wstrict-prototypes -Wmissing-prototypes \
       -Wpointer-arith -Wformat=2 -fsyntax-only file.c
    ```

6.  For target code, build with the project's devkitARM/devkitA64
    Makefiles. Do not paste host flags that override devkitPro
    architecture or linker settings. Consider `-Werror` in CI only
    for first-party code once the warning set is stable.
7.  Run the relevant tests. Where available, build portable modules
    on the host with address/undefined-behavior sanitizers — host
    success does not verify console cache or device API behavior.
8.  Review last, in `README.md` order: correctness, safety, design,
    changeability, verification, readability, consistency. Report
    what was actually run and what remains hardware-unverified.

## Examples

A minimal self-contained header and implementation. The header
compiles included first; the implementation validates the count
before the size multiplication can wrap, and marks helpers `static`.

```c
#ifndef GAME_SPRITE_BATCH_H
#define GAME_SPRITE_BATCH_H

#include <stdbool.h>
#include <stddef.h>

struct sprite_batch;

typedef struct sprite_batch sprite_batch;

/*
 * Submit a borrowed vertex array for one frame. The vertices must
 * remain valid until the call returns; the caller retains ownership.
 */
bool sprite_batch_submit(sprite_batch *batch, const void *vertices,
                         size_t vertex_count);

#endif
```

```c
#include "sprite_batch.h"

#include <stdint.h>
#include <stdlib.h>

#define SPRITE_BATCH_VERTEX_SIZE 16u

struct sprite_batch {
    size_t submitted_bytes;
};

/* Validate the count before the multiplication can wrap. */
static bool byte_count_checked(size_t vertex_count, size_t *out_bytes)
{
    if (out_bytes == NULL) {
        return false;
    }
    if (vertex_count > SIZE_MAX / SPRITE_BATCH_VERTEX_SIZE) {
        return false;
    }
    *out_bytes = vertex_count * SPRITE_BATCH_VERTEX_SIZE;
    return true;
}

bool sprite_batch_submit(sprite_batch *batch, const void *vertices,
                         size_t vertex_count)
{
    if (batch == NULL || vertices == NULL) {
        return false;
    }

    size_t byte_count = 0;
    if (!byte_count_checked(vertex_count, &byte_count)) {
        return false;
    }

    batch->submitted_bytes = byte_count;
    return true;
}
```

## Common pitfalls

❌ **Don't** multiply to size an allocation without a bounds check:
`malloc(vertex_count * sizeof(vertex))` can wrap before `malloc`
sees the result. ✅ **Do** reject
`vertex_count > SIZE_MAX / sizeof(vertex)` first, then check the
allocation result for `NULL`.

❌ **Don't** cast file bytes to a struct pointer
(`(const file_header *)bytes`). That assumes alignment, padding,
representation, and enough input bytes. ✅ **Do** verify the length
remaining, then decode fields explicitly, e.g. byte-wise little-endian
reads. Use `_Static_assert` only where layout is truly contractual.

❌ **Don't** use `volatile` to synchronize threads or to publish
buffers to a GPU/DMA. ✅ **Do** use the target synchronization API,
and at every CPU↔device boundary record the owner/allocator, last
writer, required cache/visibility action, and the event that proves
the previous reader finished.

❌ **Don't** use a function-like macro that evaluates its argument
twice (`#define SQUARE(x) ((x) * (x))` makes `SQUARE(i++)` undefined
behavior). ✅ **Do** use a `static inline` function; check its own
preconditions (e.g. multiplication overflow) separately.

❌ **Don't** write braceless one-line bodies or nested conditionals
that bury the main path. ✅ **Do** always use braces and early
returns so the normal path stays left-aligned.

❌ **Don't** guard external input with `assert(...)`, or hide side
effects inside it. ✅ **Do** validate untrusted data and return an
error; reserve assertions for internal invariants.

❌ **Don't** return an ambiguous pointer (`uint8_t
*get_texture_data(...)`) with no ownership rule. ✅ **Do** document
owned, borrowed, transferred, or static lifetime, pair create/destroy
functions, and release through one cleanup path (a single
`goto cleanup` label beats duplicating releases on every error path).

## Best practices

*   Name functions/variables `snake_case`; project types are
    `snake_case` with `_t` avoided; macros and enum constants are
    `SCREAMING_SNAKE_CASE`. Name meaning, units included
    (`size_bytes`, `vertex_count`), not storage type.
*   Mark non-exported functions and objects `static`. Export only an
    intentional API; preserve vendor API spelling only at the adapter
    boundary (`R_FAILED`, `armDCacheClean`).
*   Format mechanically: 4 spaces, no tabs, braces on the same line,
    one statement per line, spaces around binary operators, 100-column
    aim. Baseline: `BasedOnStyle: LLVM`, `IndentWidth: 4`,
    `ColumnLimit: 100`, `BreakBeforeBraces: Attach`,
    `PointerAlignment: Right`, `SortIncludes: Never`.
*   Always use braces for conditions and loops, including one-line
    bodies. Keep declarations near first use; prefer `const` for
    locals never reassigned. Do not nest ternary operators.
*   Structure functions as validate → acquire → operate → publish →
    release. Pass scalars by value, immutable bulk by `const T *`,
    mutable objects by `T *`; state array sizes in named elements or
    bytes. Avoid flag-soup parameters; use an options struct.
*   Make every header compile included first in an empty translation
    unit. Include what the header directly depends on; no function
    bodies, writable globals, or private headers in public headers.
*   Document ownership for every pointer and state the failure
    behavior (what is set on failure, whether destroy accepts `NULL`,
    whether the operation is transactional). Match each allocator
    with its own deallocator; never guess from the pointer type.
*   Define one internal error convention (a project result enum);
    translate platform codes at the boundary and preserve/log the
    original platform code. Check every fallible call; never replace
    failure with a success-shaped default such as texture ID `0`.
*   Pick integer types by meaning: `size_t` for sizes/counts/indices,
    fixed-width types for external formats and hardware fields, `bool`
    only for predicates. Validate before arithmetic: guard
    multiplication overflow, use `length <= size - offset` after
    establishing `offset <= size`, and index `i < count`.
*   Never serialize a `size_t` or raw pointer into a file format, and
    do not assume `int`/`long`/pointer width matches across 3DS and
    Switch. Check narrowing casts before applying them.
*   Treat `const`, `volatile`, `restrict`, and atomics as distinct
    promises, not synonyms. Add `restrict` only when non-aliasing is
    true and tested; avoid type-punning with unrelated pointer types.
*   Prefer `enum`, `static const`, ordinary functions, and
    `static inline` over macros. Reserve macros for include guards,
    feature switches, and genuine token substitution; parenthesize
    fully and use `do { ... } while (0)` for statement macros.
*   Keep mutable state in explicit objects at the narrowest scope
    (local → object → module → global). Maintain container invariants
    (`count <= capacity`) after every operation; check capacity
    before writing, increment count only after success.
*   Flow dependencies game → platform interface → platform
    implementation. Keep platform headers out of gameplay code, and
    keep a readable reference path beside any SIMD, fixed-point, or
    assembly fast path.
*   Budget and test against Old 3DS first; treat New 3DS resources as
    an optional separate fast path, never a silent assumption. On
    Switch, choose `armDCacheClean` vs `armDCacheFlush` by consumer
    and transfer direction, not by habit.
*   Optimize only with evidence: baseline, one metric, same hardware
    and workload. Record the measurement beside the deviation; never
    justify undefined behavior as an optimization.
*   Comment why, not what: lifetimes, units, ranges, alignment,
    endianness, error guarantees, and measured-workload rationale.
    Keep warnings clean for first-party code; use `-Wconversion` and
    `-Wsign-conversion` for focused audits rather than blindly.
*   Test boundaries that break C code: truncated/wrong-endian input,
    counts of 0, 1, capacity, capacity + 1, overflowed lengths,
    initialization failure at each allocation, and cleanup paths.
    Keep a regression test that fails on the original bug.

## Reference files

*   `c-style-guide.md` (repo root) — the full C rulebook distilled
    above: formatting baseline, ownership, integers, binary data,
    platform boundaries, tooling, and the section 18 review checklist.
*   `README.md` (repo root) — language-independent review standard:
    priority order, contract-first analysis, and finding format.
*   `markdown-style-guide.md` — formatting rules for Markdown files
    written while working on this repo.
