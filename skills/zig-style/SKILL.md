---
name: zig-style
description: Write and review Zig in this repository's style, distilled from zig-style-guide.md and README.md. Use for Zig code, .zig files, build.zig and build.zig.zon, Zig review, and Zig refactor tasks.
---

# Zig Style

Write and review Zig that follows `zig-style-guide.md` together with the
repo-wide standard in `README.md`. Keep allocation, failure, and control
flow visible in the source: prefer compile errors to crashes, and crashes
to silent bugs. Distinguish library code (API rules binding) from
application code (rules are a strong recommendation).

## When to use this skill

*   Writing new Zig in `.zig` files, including `build.zig`.
*   Reviewing, refactoring, or debugging Zig code.
*   Adding a type, error set, module, test, or package dependency.
*   Deciding on allocator or `Io` parameters, ownership, errors, or
    `comptime` use.

## When not to use this skill

*   Non-Zig languages: use that language's skill and guide instead.
*   Pure C code with no Zig wrapper: use the C style skill for the C
    itself. Zig code that wraps C follows this skill, keeping C names
    and types only at the boundary.

## Prerequisites

*   Stable Zig 0.17.x; do not use development (master) builds, because
    pre-1.0 releases change the language, standard library, and build
    system. Check with `zig version`.
*   Pin one Zig version per project in `build.zig.zon` as
    `minimum_zig_version`, and use exactly that version in CI.
*   `zig fmt` for all formatting. Do not hand-format code in a way that
    `zig fmt` would undo.
*   `README.md` read in full first (it applies to every language), then
    `zig-style-guide.md`.

## Workflow

1.  Establish the contract: who calls this code, is it library or
    application code, and what must hold on success, absence, and
    failure? See `README.md` sections 2-3.
2.  Shape the file. Name it `TitleCase` if it has top-level fields and
    is a type, `snake_case` otherwise; directories are `snake_case`.
    Start with a `//!` file comment, then imports grouped stdlib,
    package modules, local files, alphabetical within each group. Keep
    declarations private by default; mark `pub` only API members.
3.  Shape APIs before bodies: `self`, then the allocator (`gpa` or
    `arena`) and `io`, then inputs, then outputs. Give every fallible
    `pub` library function an explicit named or written-out error set.
    Take slices, not pointer-plus-length pairs.
4.  Write the code, then run the checks and fix every failure:

    ```bash
    zig fmt --check
    zig build test
    ```

    For a single file without a build, use `zig fmt --check <file>.zig`
    and `zig test <file>.zig`. A passing check is supporting evidence,
    not complete verification.
5.  Review ownership and cleanup: one documented owner per allocation,
    `defer` immediately after acquiring a resource, `errdefer` when
    ownership passes to the caller on success, and a comment on any
    error you deliberately discard.
6.  Add tests beside the code (see Best practices) for the intended
    behavior, the bug being fixed, and boundary and failure cases.
    Assert on observable effects.

## Examples

A complete, runnable file: explicit error set, unmanaged container,
`errdefer` cleanup, documented ownership, a doctest, a behavior test,
and a `main` that chooses the allocator once. Run it with
`zig test example.zig` and `zig run example.zig` (prints `beta`).

```zig
//! Splits a comma-separated line into trimmed fields.

const std = @import("std");
const assert = std.debug.assert;
const Allocator = std.mem.Allocator;

pub const ParseError = error{InvalidCharacter} || Allocator.Error;

/// Returns the fields in `line`, trimmed of surrounding spaces.
/// Caller owns the returned memory and must free it with `gpa`.
/// Returns `error.InvalidCharacter` if a field is empty.
pub fn parseFields(gpa: Allocator, line: []const u8) ParseError![][]const u8 {
    var fields: std.ArrayList([]const u8) = .empty;
    errdefer fields.deinit(gpa);

    var rest = line;
    while (true) {
        const trimmed = std.mem.trim(u8, rest, " ");
        if (trimmed.len == 0) return error.InvalidCharacter;
        const comma = std.mem.indexOfScalar(u8, trimmed, ',');
        const field = if (comma) |idx| trimmed[0..idx] else trimmed;
        const trimmed_field = std.mem.trim(u8, field, " ");
        if (trimmed_field.len == 0) return error.InvalidCharacter;
        try fields.append(gpa, trimmed_field);
        if (comma) |idx| {
            rest = trimmed[idx + 1 ..];
        } else {
            break;
        }
    }
    return fields.toOwnedSlice(gpa);
}

test parseFields {
    const gpa = std.testing.allocator;
    const result = try parseFields(gpa, "  alpha , beta,gamma ");
    defer gpa.free(result);
    try std.testing.expectEqual(@as(usize, 3), result.len);
    try std.testing.expectEqualStrings("alpha", result[0]);
    try std.testing.expectEqualStrings("beta", result[1]);
    try std.testing.expectEqualStrings("gamma", result[2]);
}

test "parseFields rejects an empty field" {
    const gpa = std.testing.allocator;
    try std.testing.expectError(error.InvalidCharacter, parseFields(gpa, "a,,b"));
}

pub fn main() !void {
    var arena_state: std.heap.ArenaAllocator = .init(std.heap.page_allocator);
    defer arena_state.deinit();
    const gpa = arena_state.allocator();

    const fields = try parseFields(gpa, "alpha, beta, gamma");
    assert(fields.len == 3);
    std.debug.print("{s}\n", .{fields[1]});
}
```

## Common pitfalls

❌ **Don't** store an allocator in a container, or hard-code
`std.heap.page_allocator` inside library code.
✅ **Do** pass `gpa`/`arena` and `io` as parameters and use unmanaged
containers initialized with `.empty`.

❌ **Don't** swallow errors with a bare `catch {}`, or use
`catch unreachable` for allocation, I/O, or input-dependent calls.
✅ **Do** propagate with `try`, handle what you must with `catch` plus
`switch`, and reserve `catch unreachable` for errors impossible by
construction, with a comment saying why.

❌ **Don't** expose inferred error sets or `anyerror` from library APIs,
or panic on bad input or allocation failure.
✅ **Do** declare a named error set ending in `Error` on every fallible
`pub` function, and return `error.OutOfMemory` instead of panicking.

❌ **Don't** use `SCREAMING_SNAKE_CASE` constants, acronym casing such as
`XMLParser`, or removed/deprecated constructs such as `usingnamespace`
or `@cImport`.
✅ **Do** keep constants `snake_case`, treat acronyms as ordinary words
(`XmlParser`, `readU32Be`), and use current names (`@backingInt`,
`std.lang`).

❌ **Don't** assert on external input, write compound assertions, or
pass a bare `bool` flag whose meaning the call site cannot see.
✅ **Do** return errors for bad input, split assertions one condition
per line, and prefer an enum or an options struct field.

❌ **Don't** read or compute on `undefined`, hold a pointer into a list
across an append that may reallocate, or recurse to input-dependent
depth.
✅ **Do** write every byte before reading, hold an index instead of a
pointer, and use an explicit stack for unbounded traversals.

## Best practices

*   Naming: types and type-returning functions `TitleCase`, functions
    `camelCase`, everything else `snake_case`; enum tags and error
    names follow the same split (`error.OutOfMemory`). Put units last
    (`timeout_ns`, `latency_ms_max`), avoid abbreviations beyond the
    universal set (`gpa`, `io`, `buf`, `ptr`, `len`), and do not repeat
    the enclosing namespace in a name.
*   Formatting: let `zig fmt` decide - 4-space indent, no tabs, at most
    100 columns per line. Lists over two items go one per line with a
    trailing comma. Use `// zig fmt: off` only for manual alignment or
    generated code, and turn it back on in the same scope.
*   Errors: `?T` for obvious absence, `E!T` for failures the caller may
    need to distinguish, assertions and `unreachable` for bugs. Carry
    extra detail through an optional diagnostics struct parameter,
    never through globals or error names.
*   Memory: document who owns returned memory and how long slices stay
    valid. Name allocator parameters `gpa` (allocates and frees) or
    `arena` (allocates, caller frees all at once); name the `Io`
    parameter `io`. Prefer values to pointers for small structs, and
    keep cleanup (`deinit`, `destroy`, `close`) returning `void`.
*   Types and APIs: named struct fields over tuples; field defaults
    only when omission is always valid; exhaustive enums for owned
    sets, non-exhaustive (`_`) for external values; `?T` over magic
    sentinels; options structs (`Options`, `<Verb>Options`) once a
    function has more than one or two settings. Unsigned types for
    counts and sizes, `usize` for in-memory lengths.
*   `comptime`: prefer concrete types, then explicit `comptime T: type`
    parameters, then runtime interfaces, and reflection last. Avoid
    `anytype`; when it is unavoidable, document the requirement and
    reject misuse early with `@compileError`. Assert layout facts in
    `comptime` blocks.
*   Control flow: list every owned enum tag in a `switch` with no
    `else` prong; let coercion do safe conversions and comment every
    `@ptrCast`, `@bitCast`, or `@constCast`. Do not disable runtime
    safety or mark functions `inline` without a benchmark.
*   C interop: wrap C libraries in a Zig module with slices, error
    unions, and explicit allocators; convert C error codes at the
    boundary in one place. `@cImport` was removed in 0.17: translate
    headers through the build system and import the result as a module.
*   Testing: put tests in the same file, after all declarations, named
    as sentence fragments (`test "parse rejects ..."`); use identifier
    names only for doctests. Allocate with `std.testing.allocator`,
    prefer the most specific `expect*` function, exercise
    out-of-memory paths with `FailingAllocator`, and skip with
    `return error.SkipZigTest` plus a `TODO(...)` reason - never
    comment a test out.
*   Build and packages: keep `build.zig` declarative, use
    `b.standardTargetOptions` and `b.standardOptimizeOption`, declare
    options with `b.option` plus a description, and provide a `test`
    step so CI needs only `zig fmt --check` and `zig build test`. Add
    dependencies with `zig fetch --save`; never edit hashes by hand.

## Reference files

*   `zig-style-guide.md` (repo root) - the authoritative Zig style
    guide this skill distills. Read it in full before designing library
    APIs or when a rule here seems to conflict with a codebase rule.
*   `README.md` (repo root) - the repo-wide code review standard; it
    applies whatever language you are writing.
*   Official references: [Zig Language Reference
    0.17.0](https://ziglang.org/documentation/0.17.0/) for naming,
    comments, errors, and allocators.
