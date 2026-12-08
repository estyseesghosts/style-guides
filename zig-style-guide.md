# Zig Style Guide

Dec 8, 2026 · @Josephine

- [Background](#background)
  - [Scope](#scope)
  - [Goals of the Style Guide](#goals-of-the-style-guide)
- [Zig Version](#zig-version)
- [Source Files and Organization](#source-files-and-organization)
  - [File Names](#file-names)
  - [One Primary Abstraction per File](#one-primary-abstraction-per-file)
  - [Imports](#imports)
  - [Declaration Order](#declaration-order)
  - [Visibility](#visibility)
  - [usingnamespace](#usingnamespace)
- [Formatting](#formatting)
  - [zig fmt](#zig-fmt)
  - [Indentation](#indentation)
  - [Line Length](#line-length)
  - [Trailing Commas and Lists](#trailing-commas-and-lists)
  - [Braces and Control Flow](#braces-and-control-flow)
  - [Opting Out of zig fmt](#opting-out-of-zig-fmt)
  - [Vertical Whitespace](#vertical-whitespace)
- [Naming](#naming)
  - [Casing Rules](#casing-rules)
  - [Choosing Names](#choosing-names)
  - [Acronyms and Abbreviations](#acronyms-and-abbreviations)
  - [Constants](#constants)
  - [Units and Qualifiers](#units-and-qualifiers)
  - [Function Names](#function-names)
  - [Allocator and Io Parameter Names](#allocator-and-io-parameter-names)
  - [Type Parameters](#type-parameters)
- [Comments and Documentation](#comments-and-documentation)
  - [File Comments](#file-comments)
  - [Doc Comments](#doc-comments)
  - [Doctests](#doctests)
  - [Implementation Comments](#implementation-comments)
  - [TODO Comments](#todo-comments)
- [Error Handling](#error-handling)
  - [Choosing a Failure Mechanism](#choosing-a-failure-mechanism)
  - [Error Sets](#error-sets)
  - [Propagating and Handling Errors](#propagating-and-handling-errors)
  - [Cleanup with defer and errdefer](#cleanup-with-defer-and-errdefer)
  - [Reporting Error Details](#reporting-error-details)
  - [Assertions](#assertions)
- [Memory and Resources](#memory-and-resources)
  - [Allocators and Io Are Parameters](#allocators-and-io-are-parameters)
  - [Choosing an Allocator](#choosing-an-allocator)
  - [Unmanaged Containers](#unmanaged-containers)
  - [Ownership and Lifetime](#ownership-and-lifetime)
  - [Arenas](#arenas)
  - [Bounded Resources](#bounded-resources)
  - [Global and Thread-Local State](#global-and-thread-local-state)
- [Types and Data](#types-and-data)
  - [Structs vs. Tuples](#structs-vs-tuples)
  - [Default Field Values](#default-field-values)
  - [Enums](#enums)
  - [Tagged Unions](#tagged-unions)
  - [Optionals vs. Sentinel Values](#optionals-vs-sentinel-values)
  - [Integer Types](#integer-types)
  - [Floating-Point Types](#floating-point-types)
  - [undefined](#undefined)
  - [Packed and Extern Layouts](#packed-and-extern-layouts)
- [Functions and APIs](#functions-and-apis)
  - [Inputs and Outputs](#inputs-and-outputs)
  - [Options Structs](#options-structs)
  - [Prefer Enums to bool Parameters](#prefer-enums-to-bool-parameters)
  - [No Overloading](#no-overloading)
  - [Write Short Functions](#write-short-functions)
  - [Recursion](#recursion)
  - [inline](#inline)
- [comptime and Generics](#comptime-and-generics)
  - [Generic Types](#generic-types)
  - [anytype](#anytype)
  - [Reflection and Type Construction](#reflection-and-type-construction)
  - [Compile-Time Assertions](#compile-time-assertions)
  - [Conditional Compilation](#conditional-compilation)
  - [Runtime Polymorphism](#runtime-polymorphism)
- [Other Zig Features](#other-zig-features)
  - [Switch Statements](#switch-statements)
  - [Loops](#loops)
  - [Casts and Coercion](#casts-and-coercion)
  - [Runtime Safety](#runtime-safety)
  - [C Interop](#c-interop)
  - [Inline Assembly and Nonstandard Code](#inline-assembly-and-nonstandard-code)
  - [Concurrency](#concurrency)
  - [Strings and Formatting](#strings-and-formatting)
  - [Logging](#logging)
- [Testing](#testing)
  - [Where Tests Live](#where-tests-live)
  - [Naming Tests](#naming-tests)
  - [Allocation in Tests](#allocation-in-tests)
  - [Checking Results](#checking-results)
  - [Skipping and Disabling Tests](#skipping-and-disabling-tests)
  - [Determinism and Fuzzing](#determinism-and-fuzzing)
- [Build System and Packages](#build-system-and-packages)
  - [build.zig](#buildzig)
  - [build.zig.zon](#buildzigzon)
  - [Third-Party Dependencies](#third-party-dependencies)
- [Exceptions to the Rules](#exceptions-to-the-rules)
  - [Existing Non-conformant Code](#existing-non-conformant-code)
  - [Code That Mirrors Something Else](#code-that-mirrors-something-else)
  - [Waivers](#waivers)
- [When in Doubt: Be Consistent](#when-in-doubt-be-consistent)
- [Sources](#sources)

## Background

Zig is a systems language and toolchain whose stated aim is software that is robust, optimal and reusable ([Zig Language Reference](https://ziglang.org/documentation/0.17.0/)). It gives the programmer direct control over memory, makes failure part of every function's type, and runs ordinary Zig code at compile time. That power is also where most of the risk lies: code that hides allocations, swallows errors or leans on clever `comptime` tricks is hard to read and harder to maintain.

This document is a style guide for Zig code. As in the Google C++ and Rust style guides, *style* here means far more than source formatting. It covers API design, error handling, memory ownership and which language features to use and when.

This guide is not a Zig tutorial: it assumes the reader knows the language. Many snippets below are fragments that leave out comments, error handling or declarations that real code would need, and some show what not to do. Do not copy them as templates.

### Scope

When applying rules about API design, distinguish two kinds of code:

- **Library code** is meant to be used by other projects, solves a general problem, and is often published as a package.
- **Application code** is written for a single program and solves a specific problem.

For library code, the rules on API design are binding. For application code they are strong recommendations: application code should favor directness over reuse, and should not grow abstractions before it needs them.

### Goals of the Style Guide

Every rule below exists to serve one or more of these goals. Knowing the goal behind a rule makes it clearer when the rule can be waived and what argument it would take to change it.

**Style rules should pull their weight**

Each rule costs every engineer the effort of remembering it. A rule earns its place only when the code it produces is noticeably better than the code we would get without it. This is why the guide says nothing about constructs that are already rare.

**Optimize for the reader, not the writer**

Code is read far more often than it is written, and the Zig Zen puts it in five words: "Favor reading code over writing code." ([Zen](https://ziglang.org/documentation/0.17.0/#Zen)). Where a rule makes code slightly longer to type but faster to understand, we take the longer code.

**Keep the important things visible**

Zig puts allocation, failure and control flow in the source text: an allocating function takes an allocator, a fallible call is marked with `try`, and there are no hidden destructors. Many rules here exist to keep it that way. Pass allocators and `Io` explicitly, propagate errors where the reader can see them, and do not bury behavior inside reflection.

**Follow upstream Zig**

The language reference ships its own short [Style Guide](https://ziglang.org/documentation/0.17.0/#Style-Guide), and `zig fmt` enforces layout. This guide builds on both and never contradicts them. Where Zig's own conventions settle a question, follow them even where other languages differ, because a reader moving between our code, the standard library and third-party packages should not have to switch dialects.

**Prefer compile errors to crashes, and crashes to silent bugs**

The Zen ranks these outcomes in this order, and so do we. Prefer designs where a misuse fails to compile, then designs where it trips a safety check or assertion, and never designs where it quietly produces a wrong answer.

**Plan for a moving language**

Zig has not reached 1.0, and each release changes the language and the standard library. Prefer constructs that survive upgrades, keep code `zig fmt`-clean so its automatic rewrites apply, and isolate the parts of a codebase that touch fast-changing APIs.

**Be consistent with existing code**

One style across a codebase lets reviewers argue about what matters. Consistency is the tie-breaker when there is no clear technical argument, and it weighs most heavily within a single file or a set of closely related files. It is not a reason to keep writing in an old style once a better one exists.

Above all, use judgment. The absence of a rule against a construct is not permission to use it, and clever or unusual code needs a stronger reason than ordinary code. When unsure, ask your project leads.

## Zig Version

Target the current stable release of Zig, which is 0.17.0 at the time of writing. Do not use development (master) builds.

Zig is pre-1.0 and every release makes breaking changes to the language, the standard library and the build system. Recent examples include the removal of `usingnamespace` and the `async` and `await` keywords in 0.15 ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)), the move of all I/O behind an `Io` interface in 0.16 ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)), and the removal of `@cImport` and a new meaning for `@bitCast` in 0.17 ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)). A codebase that tracks master pays this cost continuously and unpredictably; one that tracks stable releases pays it once per release, with release notes in hand.

Follow these rules:

- Every project pins one Zig version. Record it in `build.zig.zon` as `minimum_zig_version`, and use exactly that version in CI. The field is advisory today, so the compiler will not enforce it for you ([build.zig.zon](https://github.com/ziglang/zig/blob/master/doc/build.zig.zon.md)).
- Upgrade a codebase to a new release in one dedicated change, after reading the release notes. Run `zig fmt` first: it rewrites some deprecated syntax automatically, such as `@enumFromInt` to `@fromBackingInt` in 0.17.
- Do not use deprecated declarations in new code. Each release keeps old names alive for a cycle so that code can migrate; that cycle is not an invitation to write more of it. For example, in 0.17 prefer `std.lang` to `std.builtin` and `@backingInt` to `@intFromEnum`.
- A project that needs a feature only available on master must get approval from its project leads, and should return to a stable release as soon as one ships the feature.

Version-specific APIs named in this guide are those of 0.17.0. When a later release changes them, follow the release notes and update this guide; the principles behind each rule are meant to outlast the names.

## Source Files and Organization

In Zig every source file is a struct. Its top-level declarations are the struct's declarations, and if it has top-level fields, the file itself is a type that can be instantiated. The rules in this section follow from that model.

### File Names

Name a file in `TitleCase` if it has top-level fields, and in `snake_case` otherwise. Name directories in `snake_case`.

This is the rule from the language reference's [Names](https://ziglang.org/documentation/0.17.0/#Names) section, and it makes an import read correctly at the point of use: `@import("Tokenizer.zig")` yields a type, while `@import("http.zig")` yields a namespace.

Make file names specific. Prefer `http_server_logs.zig` to `logs.zig`, and never create catch-all files such as `utils.zig`, `helpers.zig` or `misc.zig`. A name like that says only that its author could not decide where the code belonged.

Examples of good file names:

- `Tokenizer.zig`, a file whose top-level fields make it the `Tokenizer` type
- `json.zig`, a namespace of JSON functions and types
- `http_server_logs.zig`
- `src/main.zig` and `src/root.zig`, the executable and library roots that `zig init` creates

### One Primary Abstraction per File

When a file is mostly about one type, make the file *be* that type: give it top-level fields, name it after the type, and bind `@This()` to the type's name.

```zig
//! Splits Zig source text into tokens.

const std = @import("std");
const assert = std.debug.assert;

const Tokenizer = @This();

buffer: [:0]const u8,
index: usize,

pub fn init(buffer: [:0]const u8) Tokenizer {
    return .{ .buffer = buffer, .index = 0 };
}
```

Callers then write `const Tokenizer = @import("Tokenizer.zig");`, which reads exactly like any other type declaration.

Bind `@This()` to the type's own name rather than `Self` in a file-level type: `Tokenizer` is meaningful in error messages and in code search, `Self` is not. Inside a function that returns a generic type, `const Self = @This();` is the established convention and is fine.

### Imports

Import each file or module once, into a file-scope `const` named by the naming rules: `snake_case` for a namespace, `TitleCase` for a type.

Group imports in this order, with one blank line between groups and alphabetical order within each:

1. The standard library, and aliases of standard library declarations.
2. Modules from other packages, declared in `build.zig`.
3. Files from this package, by relative path.

```zig
const std = @import("std");
const mem = std.mem;
const assert = std.debug.assert;
const Allocator = std.mem.Allocator;

const zap = @import("zap");

const Config = @import("Config.zig");
const http = @import("http.zig");
```

Put the import block at the top of the file. Some standard library files place it at the bottom instead; either works, but a project picks one place and every file follows it.

Alias types, and a small set of functions used on almost every line such as `assert`, at file scope. Call other functions through their namespace:

```zig
// Good: the namespace tells the reader where `eql` comes from.
if (mem.eql(u8, name, "main")) return;
```

```zig
// Bad: a bare `eql` looks like a function defined in this file.
const eql = std.mem.eql;
if (eql(u8, name, "main")) return;
```

#### Rationale

Unqualified lower-case names are assumed to be local. Keeping that assumption true lets a reader without cross-references tell at a glance what is defined where.

### Declaration Order

Group similar declarations together, with the public parts first. Within a file or container, prefer this order:

1. The `//!` doc comment.
2. Imports and aliases.
3. `const TypeName = @This();`, if the container is a type.
4. Fields.
5. Public constants and nested types, including error sets.
6. Initialization and teardown: `init`, `create`, `deinit`, `destroy`.
7. Other public functions.
8. Private functions.
9. Tests.

Keep fields together in one block. Do not put long function bodies inside a nested type declaration when they can live at file scope.

### Visibility

Mark a declaration `pub` only if it is part of the API. Zig declarations are private by default, and that default is right for everything else.

- Do not make a declaration `pub` so that tests can reach it. Tests in the same file already see private declarations.
- A package's root source file defines its public API, because users of the module can reach only what that file exposes. Re-export from the root only what users should depend on.
- Treat a public declaration of another package that is documented as internal, or lives in a namespace named `internal`, as private. Do not use it.

### usingnamespace

`usingnamespace` was removed from the language in 0.15. The release notes explain why: it made it hard to find where a declaration came from, it confused tooling, and it encouraged poor namespacing ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)). When migrating old code, declare things unconditionally and rely on lazy compilation, switch on the target inside the declaration itself, and replace mixins with a zero-size field reached through `@fieldParentPtr`.

## Formatting

Formatting rules are fairly arbitrary, and Zig settles most of them with a tool. The rules below say how to use that tool and cover the few choices it leaves to the author.

### zig fmt

All Zig code must be formatted with `zig fmt`. CI runs `zig fmt --check` and fails on any difference.

`zig fmt` fixes indentation, brace placement, spacing and the source-encoding recommendations from the language reference: UTF-8 text with LF line endings ([Source Encoding](https://ziglang.org/documentation/0.17.0/#Source-Encoding)). It also performs some automatic upgrades between Zig releases, which only works on code it can already parse and format. Do not hand-format code in a way that `zig fmt` would undo.

### Indentation

Indent 4 spaces at a time. Do not use tabs.

This is the language reference's rule ([Whitespace](https://ziglang.org/documentation/0.17.0/#Whitespace)) and `zig fmt` enforces it. Note that it differs from the 2-space indent in the Google C++ and Shell guides; in Zig code, follow Zig.

### Line Length

Keep lines to at most 100 columns.

The language reference asks for a line length of about 100, applied with common sense. We treat 100 as the limit, with these exceptions:

- A string literal that cannot be split without harming searchability, such as a URL.
- A comment line containing a URL or example command longer than 100 columns.
- An `@import` path.

`zig fmt` does not wrap long lines for you. Break them yourself, using trailing commas (below) to tell the formatter how. For long text, use a multiline string literal rather than concatenating short literals:

```zig
const usage =
    \\Usage: indexer [options] <path>
    \\
    \\Options:
    \\  --jobs <n>   Number of worker threads.
    \\  --verbose    Print each file as it is indexed.
    \\
;
```

### Trailing Commas and Lists

If a list has more than two items, put each item on its own line and end the last one with a comma.

This rule comes from the language reference and applies to struct literals, array literals, function parameters and arguments, `switch` prongs and enum members alike. `zig fmt` keys its layout on the trailing comma: with one, it puts each item on its own line; without one, it joins the items onto a single line. The trailing comma also keeps diffs small when an item is added.

```zig
// Fits on one line, two items: no trailing comma.
const origin: Point = .{ .x = 0, .y = 0 };

// More than two items: one per line, trailing comma.
const config: Config = .{
    .port = 8080,
    .host = "localhost",
    .max_connections = 128,
};

pub fn connect(
    gpa: Allocator,
    io: std.Io,
    address: Address,
    options: ConnectOptions,
) ConnectError!*Connection {
    ...
}
```

### Braces and Control Flow

Put an opening brace on the same line as the statement that opens it, unless the statement had to wrap.

The body of `if`, `while` and `for` goes in braces. The braces may be left out only when the whole statement, condition and body, fits on one line. Never leave them out in an `if` with an `else` that spans lines.

```zig
// Good: the whole statement is on one line.
if (index >= tokens.len) return error.EndOfStream;

// Good: braces on every branch.
if (count == 0) {
    return null;
} else {
    count -= 1;
}
```

```zig
// Bad: the body is on its own line without braces.
if (count == 0)
    return null;
```

### Opting Out of zig fmt

You may disable formatting with `// zig fmt: off` and `// zig fmt: on`, but only in these situations:

- **Manual alignment.** Rows of a table or matrix that are much easier to read when their columns line up.
- **Generated code**, though it is better to run the generator from `build.zig` and not check its output in at all.

Always turn formatting back on in the same scope. Formatting must not be disabled for personal style preferences.

```zig
// zig fmt: off
const opcodes = [_]OpcodeInfo{
    .{ .name = "add",  .code = 0x01, .operands = 2 },
    .{ .name = "jump", .code = 0x10, .operands = 1 },
    .{ .name = "halt", .code = 0xff, .operands = 0 },
};
// zig fmt: on
```

### Vertical Whitespace

Use blank lines sparingly, the way paragraph breaks are used in prose: to separate closely related chunks of code. Do not start or end a block with a blank line, and do not use more than one blank line in a row.

## Naming

The most important consistency rules are those that govern naming. In Zig, casing carries more meaning than in most languages: types are ordinary compile-time values, so the case of a name is often the only cue that a value is a type, or that a function returns one. Neither the compiler nor `zig fmt` enforces these rules, so reviewers must.

### Casing Rules

Follow the casing rules of the language reference ([Names](https://ziglang.org/documentation/0.17.0/#Names)). In short: types are `TitleCase`, functions are `camelCase`, and everything else is `snake_case`.

| Kind of name | Style | Examples |
| --- | --- | --- |
| Type or type alias | `TitleCase` | `Tokenizer`, `const Index = u32;` |
| Function that returns `type` | `TitleCase` | `ArrayList`, `BoundedQueue` |
| `comptime` parameter of type `type` | `TitleCase` | `comptime T: type` |
| Other function, or variable holding a function pointer | `camelCase` | `parseHeader`, `readU32Be` |
| Namespace: a struct with no fields, never instantiated | `snake_case` | `std.mem`, `json` |
| Variable, constant, parameter, field | `snake_case` | `max_connections`, `buffer` |
| Enum tag, union field | `snake_case` | `.read_only`, `.end_of_stream` |
| Error name | `TitleCase` | `error.OutOfMemory` |
| Label | `snake_case` | `outer: while (true)` |
| File with top-level fields / other file | `TitleCase` / `snake_case` | `Tokenizer.zig` / `json.zig` |
| Directory | `snake_case` | `src/http_server/` |

The last rows on error names and labels are not in the language reference. Error names follow the standard library's long-standing convention; labels follow the rule for everything else. Enum tags also fall under "everything else", and the standard library is converging on it: 0.17 renamed the optimization mode tags to `debug`, `safe`, `fast` and `small` ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)).

This example, modeled on the language reference's own, shows the rules together:

```zig
const std = @import("std");
const http_server = @import("http_server.zig");
const XmlParser = @import("XmlParser.zig");

const max_redirects = 10;
var request_count: u64 = 0;

const Header = struct {
    name: []const u8,
    value: []const u8,
};

const Method = enum { get, post, delete };

fn RingBuffer(comptime T: type, comptime capacity: usize) type {
    return struct {
        items: [capacity]T,
        head: usize,
    };
}

fn parseHeader(line: []const u8) error{MalformedHeader}!Header {
    ...
}

const onRequest: *const fn (*Request) void = &handleRequest;
```

### Choosing Names

Give things names that make their purpose clear to a new reader, even one from a different team. A name should be as descriptive as its scope is wide: a loop index in a three-line loop can be `i`, while a public function in a library should be understandable from a call site far away.

Avoid words that carry no meaning in a type name. The language reference singles out `Value`, `Data`, `Context`, `Manager`, `State`, `utils` and `misc`: if a name needs one of them, the thing it names probably needs a better category ([Avoid Redundancy in Names](https://ziglang.org/documentation/0.17.0/#Avoid-Redundancy-in-Names)).

Do not repeat the enclosing namespace in a name. Every declaration already has a fully qualified name, so the namespace provides the context:

```zig
// Good: callers write `json.Value` and `json.parse`.
pub const Value = union(enum) { ... };
pub fn parse(gpa: Allocator, text: []const u8) ParseError!Value { ... }
```

```zig
// Bad: callers write `json.JsonValue` and `json.parseJson`.
pub const JsonValue = union(enum) { ... };
pub fn parseJson(gpa: Allocator, text: []const u8) ParseError!JsonValue { ... }
```

### Acronyms and Abbreviations

Treat acronyms, initialisms and proper nouns as ordinary words, even when they are two letters long. Write `XmlParser`, `xml_document`, `HttpClient` and `readU32Be`, never `XMLParser` or `HTTPClient`.

This is the language reference's rule. Some well-known Zig codebases capitalize acronyms instead (TigerBeetle writes `VSRState` ([TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md))); we follow upstream.

Do not abbreviate by deleting letters within a word, and avoid abbreviations that a reader outside the project would not know. A short list of abbreviations is universal in Zig code and always fine: `i` and `j` for indexes, `T` for a type parameter, `len`, `buf`, `ptr`, `fd`, `gpa` and `io`.

### Constants

Name constants like any other value, in `snake_case`. Do not use `SCREAMING_SNAKE_CASE`.

```zig
const max_connections = 1024;     // Good
const MAX_CONNECTIONS = 1024;     // Bad
```

The exception is a name that mirrors an established external convention, such as the C error code `ENOENT` or a constant from a hardware datasheet. The language reference allows this explicitly.

### Units and Qualifiers

Put units and qualifiers at the end of a name, ordered from most to least significant: `latency_ms_max`, not `max_latency_ms`.

This rule comes from [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md). Related names then line up and sort together (`latency_ms_min`, `latency_ms_max`), and the unit is always in the same place. Always include the unit in the name of a value that has one: `timeout_ns`, not `timeout`.

### Function Names

Name functions with a verb phrase in `camelCase`: `parseHeader`, `appendSlice`. A function that returns `bool` reads as a question: `isEmpty`, `hasPrefix`.

Use the standard library's names for lifecycle functions so that callers know what to pair them with:

| Function | Returns | Paired with |
| --- | --- | --- |
| `init` | a value `T` | `deinit`, which releases what the value holds |
| `create` | a heap pointer `*T` | `destroy`, which also frees the pointer |

A type that owns nothing has an `init` and no `deinit`. A type with a `deinit` must document whether it is safe to call more than once.

### Allocator and Io Parameter Names

Name an `Allocator` parameter after what the function may do with it:

- `gpa`: the function may allocate, resize and free. Memory it does not hand back to the caller, it frees.
- `arena`: the function may allocate and never frees; the caller releases everything at once. A function that takes `arena` may not be passed a general-purpose allocator without leaking.

Much of the newer standard library code follows this convention. Use the plain name `allocator` only where neither name fits. Name an `std.Io` parameter `io`.

### Type Parameters

A type parameter that can be any type may be named `T`. When a type parameter has a role, name the role: `Key` and `Value` in a map, `Writer` in a function that writes. Since a type parameter is a value of type `type`, it is always `TitleCase`.

## Comments and Documentation

Comments are vital to keeping code readable, but the best code documents itself through good names and types. Write comments for the next person to work on the code, who may well be you.

Zig has three kinds of comment, and each has one job ([Comments](https://ziglang.org/documentation/0.17.0/#Comments)):

| Syntax | Kind | Documents |
| --- | --- | --- |
| `//` | Normal comment | Implementation details. Ignored by tools. |
| `///` | Doc comment | The declaration that immediately follows it. |
| `//!` | Top-level doc comment | The container that holds it: the file, or a struct. Must come first in that container. |

Doc comments are part of the grammar. They feed the documentation generator and editor hovers, and one placed where nothing can be documented, such as in the middle of an expression, is a compile error. Use `///` and `//!` for documentation and `//` for everything else; never use `///` for an implementation comment just to make it stand out.

### File Comments

Start every file with a `//!` comment that describes its contents.

For a file that is a type, the comment describes the type: what it is for, how to use it, and any thread-safety rules. For a namespace, describe what the declarations have in common, so that future authors know what belongs there and what does not.

```zig
//! A fixed-capacity, single-producer single-consumer queue.
//!
//! Push and pop never allocate. Exactly one thread may call `push`
//! and exactly one other thread may call `pop`; no other use is safe.
```

If your project requires license boilerplate, put it in plain `//` comments above the `//!` block.

### Doc Comments

Every public declaration has a `///` doc comment unless it is simple and obvious, such as a field whose name and type say everything. Private functions that are not obvious get one too: the comment will show up in editor hovers for the next maintainer.

Write doc comments with an implied subject of "this function", starting with a verb: "Returns the…", not "Return the…". Cover what a caller needs and leave out how the function works:

- What the inputs and outputs are. Refer to parameters in backticks.
- **Ownership and lifetime.** If the function returns memory, say who owns it and how to free it, for example "Caller owns the returned memory." If the result points into an argument or into `self`, say how long it stays valid. The language reference asks every API that deals in pointers to document both ([Lifetime and Ownership](https://ziglang.org/documentation/0.17.0/#Lifetime-and-Ownership)).
- Whether the function keeps a pointer or slice argument after it returns.
- Each error in the error set that a caller might want to handle, and when it occurs.
- Preconditions, and what happens when they are violated (below).
- Thread-safety and performance characteristics, when they are not what a reader would assume.

Use the language reference's vocabulary for preconditions ([Doc Comment Guidance](https://ziglang.org/documentation/0.17.0/#Doc-Comment-Guidance)):

- **Asserts** means a violation is safety-checked: it panics in any build with runtime safety enabled.
- **Assumes** means a violation is unchecked Illegal Behavior: the program may do anything.

```zig
/// Returns a copy of `path` with every `.` and `..` component resolved.
///
/// Caller owns the returned memory and must free it with `gpa`.
/// Asserts that `path` is not empty.
/// Returns `error.EscapesRoot` if a `..` component would climb above
/// the first component of `path`.
pub fn normalize(
    gpa: Allocator,
    path: []const u8,
) error{ OutOfMemory, EscapesRoot }![]u8 {
    ...
}
```

Do not repeat what the name already says. Repeating information across a family of similar functions is fine, and the language reference encourages it, because a reader hovering over one function sees only that function's comment.

```zig
/// Normalizes the path.     <-- Bad: says nothing the name does not.
pub fn normalize(gpa: Allocator, path: []const u8) ![]u8 { ... }
```

### Doctests

Show how to use a declaration with a doctest: a `test` named by an identifier rather than a string.

```zig
test normalize {
    const gpa = std.testing.allocator;
    const result = try normalize(gpa, "a/./b/../c");
    defer gpa.free(result);
    try std.testing.expectEqualStrings("a/c", result);
}
```

A doctest appears in the generated documentation for the declaration it names, and `zig test` runs it, so unlike an example in a comment it cannot silently go stale ([Doctests](https://ziglang.org/documentation/0.17.0/#Doctests)). Keep doctests short and focused on usage. They complement doc comments and do not replace them.

### Implementation Comments

Comment code that is tricky, surprising or important. Explain *why* the code does what it does; a reader who knows Zig can already see *what* it does.

```zig
// Bad: restates the code.
// Increment the index.
i += 1;
```

```zig
// Good: explains a decision the code cannot.
// Skip the byte-order mark. Editors on some platforms add one, and the
// grammar treats it as an invalid token anywhere but here.
if (mem.startsWith(u8, source, "\xEF\xBB\xBF")) source = source[3..];
```

Write comments as full sentences with capitalization and punctuation. Short end-of-line comments may be phrases.

Some constructs always need a comment, because their correctness rests on something the code cannot show. Later sections list them: `catch unreachable`, initialization to `undefined`, pointer and bit casts, and disabled runtime safety.

### TODO Comments

Use `TODO` comments for code that is temporary, a short-term fix, or good enough but not right. Write `TODO` in capitals, followed by the issue number or the name of the person with the most context, in parentheses.

```zig
// TODO(#4512): Handle CRLF line endings.
// TODO(kmorgan): Replace the linear scan once tables exceed 1000 entries.
```

A `TODO` is not a promise that the named person will fix the problem. When it describes a future condition, make the condition specific: "Remove after all callers migrate to `parseV2`", not "Remove later".

## Error Handling

Report failures a caller can handle with error unions, absence with optionals, and bugs with assertions. Never discard an error without saying why.

### Choosing a Failure Mechanism

Choose the mechanism that matches the contract of the function.

**Use an optional `?T` for simple absence**, where the reason is obvious and the caller would gain nothing from more detail: a lookup that finds nothing, an iterator that is done.

```zig
/// Returns the index of the first `needle` in `haystack`, or null.
pub fn indexOf(haystack: []const u8, needle: u8) ?usize { ... }
```

**Use an error union `E!T` for failures the caller can anticipate and may want to tell apart.** These are usually caused by the outside world: a missing file, a closed connection, malformed input, an allocation that fails. Correct code cannot prevent them with checks ahead of time, so the caller must decide what to do.

```zig
pub fn parsePort(text: []const u8) error{ InvalidCharacter, Overflow }!u16 { ... }
```

**Use assertions, `unreachable` and panics for bugs.** A violated precondition or a broken invariant means the program is wrong, and the fix belongs in the code, not in an error handler.

Two cases deserve emphasis:

- **Library code must not panic on bad input.** Data from a file, a network or a user is not a precondition. Return an error.
- **Library code must not panic on allocation failure.** Return `error.OutOfMemory`. The language reference explains why: not every system overcommits memory, embedded and real-time systems cannot, and only a library that reports allocation failure can be reused by one that must survive it ([Heap Allocation Failure](https://ziglang.org/documentation/0.17.0/#Heap-Allocation-Failure)). An application may decide, at its top level, to exit on `error.OutOfMemory`.

### Error Sets

Public functions in library code declare an explicit error set.

#### Definition

An error set is either written out, as in `error{ EndOfStream, InvalidHeader }!Header`, or inferred by the compiler from the function body, as in `!Header`. Named error sets can be merged with `||`.

#### Pros

- An inferred error set is always accurate and costs nothing to maintain.
- It is concise, especially in private helpers with many fallible calls.

#### Cons

- An inferred error set changes whenever the implementation does. Adding one internal call can add an error to the API and break every caller that switches exhaustively on the set.
- A reader of the declaration cannot see which errors to expect.
- Inferred error sets do not work with recursion, and make it awkward to take a function pointer or to keep the set the same across targets ([Inferred Error Sets](https://ziglang.org/documentation/0.17.0/#Inferred-Error-Sets)).

#### Decision

In library code, every `pub` function that can fail returns a named or written-out error set. Private functions and application code may use inferred error sets.

Name an error set after what fails, ending in `Error`: `ParseError`, `ConnectError`. Build larger sets from smaller ones with `||`. Give errors specific `TitleCase` names that tell the caller what to do differently: `error.ConnectionRefused`, not `error.Failed`.

Do not use `anyerror` in an API. It is acceptable only at the edges of a program, such as the return type of `main` or a type-erased callback whose callers cannot know the set.

```zig
pub const ReadError = error{ EndOfStream, ConnectionReset };
pub const ParseError = error{ InvalidHeader, UnsupportedVersion };

pub fn readMessage(
    gpa: Allocator,
    stream: *Stream,
) (ReadError || ParseError || Allocator.Error)!Message {
    ...
}
```

### Propagating and Handling Errors

Propagate with `try`. Handle with `catch`, and when only some errors are handled, switch on them and pass the rest on:

```zig
const config = loadConfig(gpa, path) catch |err| switch (err) {
    error.FileNotFound => Config.default,
    else => |e| return e,
};
```

Use `catch value` with a fallback only when that fallback is correct for every error in the set, including ones added later.

Zig will not let you ignore an error union by accident. Do not ignore one on purpose without a comment. An empty `catch {}` hides every failure, present and future, so it is allowed only for best-effort work whose failure truly does not matter, and it must say so:

```zig
// Best effort: a stale lock file is cleaned up on the next start.
lock_file.delete() catch {};
```

#### catch unreachable

`catch unreachable` asserts that an error cannot happen. In safe builds it panics if it does; in `ReleaseFast` and `ReleaseSmall` builds the optimizer assumes it never does ([unreachable](https://ziglang.org/documentation/0.17.0/#unreachable)), so a wrong assumption becomes undefined behavior.

Use it only when the error is impossible by construction, and say why in a comment:

```zig
// `buf` holds 20 bytes, enough for any u64 in decimal.
const text = std.fmt.bufPrint(&buf, "{d}", .{id}) catch unreachable;
```

Never use `catch unreachable` for allocation failure, I/O, or anything that depends on input.

### Cleanup with defer and errdefer

Release a resource with `defer` on the line immediately after acquiring it. When ownership passes to the caller on success, use `errdefer` instead, so the resource is released only if a later step fails.

```zig
pub fn create(gpa: Allocator, name: []const u8) error{OutOfMemory}!*Node {
    const node = try gpa.create(Node);
    errdefer gpa.destroy(node);

    const owned_name = try gpa.dupe(u8, name);
    node.* = .{ .name = owned_name, .children = .empty };
    return node;
}
```

Placing cleanup next to acquisition means every exit path is covered without being written out, and a reader can check the pairing without scrolling ([errdefer](https://ziglang.org/documentation/0.17.0/#errdefer)).

Cleanup must not fail. The Zen holds that resource deallocation must succeed, so `deinit`, `destroy` and `close`-style functions return `void`. Note that 0.17 removed the `errdefer |err|` capture ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)); log an error where it is handled, not in an `errdefer`.

### Reporting Error Details

Zig errors are values without a payload. When a caller needs more than the error name, such as the line and column of a syntax error, accept an optional pointer to a diagnostics struct and fill it in on failure.

```zig
pub const Diagnostics = struct {
    line: u32 = 0,
    column: u32 = 0,
    message: []const u8 = "",
};

/// On error, fills in `diagnostics`, if it is not null.
pub fn parse(
    gpa: Allocator,
    source: []const u8,
    diagnostics: ?*Diagnostics,
) ParseError!Ast {
    ...
}
```

Do not store error details in global or thread-local state, and do not encode them in the error name.

### Assertions

Assert preconditions, postconditions and invariants with `std.debug.assert`. Assertions document assumptions in a form the compiler checks in safe builds, and they turn a silent corruption into an immediate crash near its cause.

- Assert generously. [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) asks for an average of at least two assertions per function; that density is a good target for code where correctness is critical.
- Split compound assertions: write `assert(a); assert(b);` rather than `assert(a and b);`, so that a failure tells you which condition broke.
- An assertion must have no side effects. In `ReleaseFast` and `ReleaseSmall` builds `assert(x)` is `if (!x) unreachable;`, and a false assertion is undefined behavior.
- Never assert on external input. That is what errors are for.

`assert` takes no message. When the reason an assertion holds is not obvious, put it in a comment on the line above. When a user is likely to see the failure, call `std.debug.panic` with the values that explain it.

```zig
// `items` is filled from a priority queue, so it is already sorted.
assert(std.sort.isSorted(u32, items, {}, std.sort.asc(u32)));
```

## Memory and Resources

Pass allocators and `Io` as parameters, give every allocation one documented owner, and release resources next to where they are acquired.

### Allocators and Io Are Parameters

Library code never chooses an allocator or an I/O implementation for its caller. A function that allocates takes an `Allocator` parameter; a function that performs I/O takes an `std.Io` parameter.

Zig has no default allocator, and the language reference recommends that libraries accept an `Allocator` and let their users decide ([Choosing an Allocator](https://ziglang.org/documentation/0.17.0/#Choosing-an-Allocator)). Since 0.16 the same holds for I/O: file, network, timer and synchronization operations go through an `Io` instance, and most such APIs take it as an argument, as in `file.close(io)` ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)).

In practice:

- Choose the allocator and the `Io` implementation once, in `main` or in a test, and pass them down.
- Do not hard-code `std.heap.page_allocator` or any other allocator inside a library function, and do not keep one in a global variable.
- Put the allocator and `io` parameters first, right after any `self` parameter, as in `connect(gpa, io, address, options)`.

#### Rationale

An explicit allocator makes the cost of a call visible at the call site, lets tests detect leaks and inject failures, and lets the program choose a strategy (an arena per request, a fixed buffer, a fast general-purpose allocator) without changing the library. An explicit `Io` does the same for blocking and concurrency.

### Choosing an Allocator

Follow the decision order in the language reference, adjusted for 0.17:

| Situation | Use |
| --- | --- |
| Library code | An `Allocator` parameter, chosen by the caller |
| The program links libc | `std.heap.c_allocator` |
| The maximum memory needed is known at compile time | `std.heap.FixedBufferAllocator` |
| A command-line program that runs start to finish | An `std.heap.ArenaAllocator`, freed once at exit |
| Repeated cycles of work, such as requests or frames | An arena reset each cycle, or a fixed buffer when the cycle is bounded |
| Tests | `std.testing.allocator`; `std.testing.FailingAllocator` to exercise out-of-memory paths |
| General purpose, debug builds | The safety-checking general-purpose allocator: `SafeAllocator` in 0.17, which replaces the deprecated `std.heap.DebugAllocator` |
| General purpose, optimized for speed | `std.heap.smp_allocator` |

Sources: [Choosing an Allocator](https://ziglang.org/documentation/0.17.0/#Choosing-an-Allocator) and the [0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html).

### Unmanaged Containers

Data structures do not store an allocator. Pass the allocator to each method that allocates or frees, and initialize with `.empty`.

Since 0.15, `std.ArrayList` is unmanaged by default, and the managed variants are deprecated and slated for removal. The release notes give the reasons: a stored allocator complicates method signatures, prevents static initialization and costs memory in every instance ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)). Design your own types the same way.

```zig
var names: std.ArrayList([]const u8) = .empty;
defer names.deinit(gpa);

try names.append(gpa, "zig");
try names.append(gpa, "fmt");
```

A type should store an allocator only when almost every operation on it allocates and a mismatched allocator would be an easy, dangerous mistake. Document the choice.

### Ownership and Lifetime

Every allocation has exactly one owner, responsible for freeing it with the allocator that created it.

- Document ownership on every function that returns memory or retains a pointer. "Caller owns the returned memory" is the standard phrasing ([Lifetime and Ownership](https://ziglang.org/documentation/0.17.0/#Lifetime-and-Ownership)).
- Document lifetimes that end early. A slice of `list.items` is valid only until the list next resizes, and a pointer to a local variable is invalid once its function returns ([Where are the bytes?](https://ziglang.org/documentation/0.17.0/#Where-are-the-bytes)).
- Prefer values to pointers for small structs. A copy is cheap and raises no lifetime questions.
- Do not hold a pointer to a container's element across an operation that can resize the container. Hold an index instead.

```zig
// Bad: `first` dangles if `append` reallocates.
const first = &list.items[0];
try list.append(gpa, item);
first.count += 1;
```

```zig
// Good: an index stays valid across the append.
const first_index = 0;
try list.append(gpa, item);
list.items[first_index].count += 1;
```

Returning the address of a local variable has been a compile error since 0.16, but the compiler cannot catch every way a pointer can outlive its memory ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)). The rules above still apply.

### Arenas

Use an arena for a group of allocations that share one lifetime, such as everything built while handling a request or parsing a file. Free the arena once, instead of freeing each allocation.

A function whose parameter is named `arena` may allocate without freeing, so callers must not pass it a general-purpose allocator. A function whose parameter is named `gpa` must free whatever it does not return, so it can be passed either.

### Bounded Resources

For long-running services and other code where predictability matters, bound everything. Give every loop and queue a fixed upper limit, and assert loops that must never end. Where practical, allocate all memory at startup and none afterwards, as [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) requires. This is a recommendation, not a rule: many programs are better served by an arena per unit of work.

### Global and Thread-Local State

Avoid mutable container-level `var` declarations. Pass state explicitly instead, so that tests can create as many independent instances as they need.

Container-level initializers are evaluated at compile time, so Zig has no static-initialization-order problem. The cost of a global is that it is shared: by every test, every thread and every instance of the code that uses it. Constants are fine. Use `threadlocal` only when there is no reasonable way to pass the state, and document who initializes it.

## Types and Data

Choose types that make invalid states hard to express: named fields over positions, enums over flags, optionals over magic values.

### Structs vs. Tuples

Prefer a struct with named fields to a tuple whenever the elements have meaningful names.

A tuple can save a type declaration, but `result[1]` tells the reader nothing that `result.bytes_read` would not tell better. Tuples are fine in generic code where the elements have no specific meaning, and for formatting arguments such as `.{ name, count }`.

### Default Field Values

Give a field a default value only if every instance that omits it is valid.

A default that leaves an instance half-configured, such as an empty `path` that every caller is expected to override, hides a required argument. Make such a field required instead, and let the compiler insist on it.

When a type has a natural starting state, expose it as a constant, and let callers name it with a declaration literal, just as `std.ArrayList` offers `.empty`:

```zig
pub const Stats = struct {
    count: u64,
    sum: u64,

    pub const zero: Stats = .{ .count = 0, .sum = 0 };
};

var stats: Stats = .zero;
```

### Enums

- Use an exhaustive enum for a closed set of values that you own, and switch on it without an `else` prong, so that adding a tag produces a compile error at every place that must handle it.
- Use a non-exhaustive enum, with a trailing `_`, for values that come from outside the program, such as a field in a file format or protocol. Unknown values remain representable, and every `switch` must handle them.
- Give an enum an explicit integer type only when its numeric values matter, for serialization or interop. Then assign every value explicitly.

```zig
/// Message types on the wire. New versions of the protocol may add more.
pub const MessageType = enum(u8) {
    hello = 1,
    data = 2,
    goodbye = 3,
    _,
};
```

### Tagged Unions

Use a tagged union, `union(enum)`, for a value that is one of several alternatives. Switch on it with payload captures rather than checking the tag and then reading a field.

Use a bare `union` or an `extern union` only when you need a specific memory layout, for example to match a C type.

```zig
pub const Token = union(enum) {
    number: i64,
    identifier: []const u8,
    end_of_file,
};

switch (token) {
    .number => |n| try emitNumber(n),
    .identifier => |name| try emitName(name),
    .end_of_file => return,
}
```

### Optionals vs. Sentinel Values

Use an optional `?T` to represent "no value". Do not use magic values such as `-1`, `0` or the maximum integer.

The compiler forces every reader of a `?T` to handle the null case; nothing forces anyone to check for `-1`.

**Exception:** In compact, performance-critical data structures, an optional can cost space. There, a sentinel is acceptable if it is named and typed. A common idiom is a non-exhaustive enum with a `none` tag:

```zig
/// Index into `nodes`, or `.none`.
pub const NodeIndex = enum(u32) {
    none = std.math.maxInt(u32),
    _,
};
```

### Integer Types

Use unsigned integer types for values that cannot be negative, such as counts, sizes and indexes. Use `usize` for in-memory lengths and indexes, and fixed-width types such as `u32` or `i64` for values with a defined size, such as fields of a file format.

This differs deliberately from the Google C++ guide, which discourages unsigned types because unsigned arithmetic silently wraps. In Zig, overflow of any integer type is Illegal Behavior that safe builds detect, so an unsigned type documents the range without hiding bugs.

- Use arbitrary-width integers, such as `u3` or `u48`, only when the range is the point: fields of a packed struct, shift amounts, bit counts.
- Use the wrapping operators (`+%`, `-%`, `*%`) and saturating operators (`+|`, `-|`, `*|`) only when wrapping or saturation is the intended meaning, as in hashes and checksums. Comment the reason.
- Prefer implicit widening coercion to explicit casts. Narrow with `@intCast` only when the range is guaranteed; otherwise check it with `std.math.cast`, which returns an optional.
- Use C integer types such as `c_int` only at a C boundary.
- Use `_` separators in long literals: `1_000_000`, `0xffff_0000`.

### Floating-Point Types

Use `f32` and `f64`. Use `f16`, `f80`, `f128` or `c_longdouble` only for interop or a specific numeric need.

Write a float literal, with a decimal point, when you mean a float. Since 0.15, coercing an integer that a float type cannot represent exactly is a compile error, and the fix is to write the literal as a float, such as `123_456_789.0` ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)).

### undefined

Initialize a variable to `undefined` only when every byte will be written before it is read. Never read, compare or do arithmetic on an `undefined` value.

`undefined` means "no meaningful value", not zero, and safe builds may fill it with a pattern to expose misuse. The 0.15 release notes put it plainly: avoid any operation on `undefined` ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)). Typical correct uses are a buffer that is filled immediately and an output parameter.

```zig
var buf: [4096]u8 = undefined;
const n = try reader.readSliceShort(&buf);
process(buf[0..n]);
```

If the write that makes the value valid is not obvious, say where it happens in a comment. To represent "not set yet", use an optional.

### Packed and Extern Layouts

Use a plain `struct` unless you need a particular memory layout. The compiler may reorder the fields of a plain struct, which is what you want almost always.

- Use `extern struct` and `extern union` only to match the C ABI.
- Use `packed struct` for bit-level layouts such as hardware registers and wire formats, and give it an explicit backing integer: `packed struct(u32)`.
- Assert the size of any type whose layout matters, at compile time:

```zig
comptime {
    assert(@sizeOf(Header) == 16);
    assert(@bitSizeOf(Flags) == 32);
}
```

## Functions and APIs

### Inputs and Outputs

Prefer return values to output parameters. Zig returns structs, tuples and error unions by value, so an output parameter is rarely needed and usually less readable.

Order parameters the same way everywhere:

1. `self`, for a method.
2. The allocator (`gpa` or `arena`), then `io`.
3. Inputs.
4. Outputs and in/out parameters, including an optional `diagnostics` pointer.

For each parameter, pick the narrowest type that fits:

- **Pass structs by value** unless the function must modify the caller's copy or needs its address. Do not switch to `*const T` on a guess about performance; measure first.
- **Use `*T`** for a value the function modifies, and `?*T` when that argument is optional.
- **Use slices**, never a pointer plus a separate length. Take `[]const u8` for strings, and require a sentinel-terminated `[:0]const u8` only when the bytes are passed on to C.
- **Take `[]const T` rather than `*const std.ArrayList(T)`** when the function only reads the items. Any contiguous memory can then be passed.

Avoid APIs that keep a pointer or slice argument after the call returns. When one must, document it, and prefer to have the function copy what it needs.

### Options Structs

When a function has more than one or two optional settings, take them as a struct with default field values, named `Options` inside the type or `<Verb>Options` at file scope.

```zig
pub const ConnectOptions = struct {
    timeout_ns: u64 = 30 * std.time.ns_per_s,
    retries_max: u8 = 3,
    tls: Tls = .required,
};

pub fn connect(
    gpa: Allocator,
    io: std.Io,
    address: Address,
    options: ConnectOptions,
) ConnectError!*Connection { ... }

// Call sites name each setting they change.
const conn = try connect(gpa, io, address, .{ .retries_max = 0 });
```

Every setting is named at the call site, the function signature stays short, and new options can be added without touching callers. When a default matters to the correctness of a particular call, spell it out at that call site anyway, because defaults can change between versions of a library ([TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md)).

### Prefer Enums to bool Parameters

Use an enum parameter, or a field in an options struct, instead of a `bool` whose meaning is not obvious at the call site.

```zig
// Bad: what does `true` mean?
try cache.store(key, value, true);

// Good: the call site says it.
try cache.store(key, value, .overwrite);
```

### No Overloading

Zig has no function overloading and no default arguments, and code should not imitate them. Do not write one function that takes `anytype` and switches on its type to do different things. Give each variant its own name, as the standard library does with `parseInt` and `parseFloat`.

### Write Short Functions

Prefer small, focused functions. When a function grows past about 70 lines, consider whether it can be split without obscuring the structure of the program.

There is no hard limit here; [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) makes 70 lines one. Long functions are harder to test and easier to break during later changes.

### Recursion

Do not use recursion whose depth depends on input. Use an explicit stack, such as an `std.ArrayList`, instead.

The language reference warns that Zig does not yet protect against stack overflow, so deep recursion is a crash waiting for a large enough input ([Recursion](https://ziglang.org/documentation/0.17.0/#Recursion)). Recursion also prevents inferred error sets. Recursion with a small, fixed bound, such as walking a tree of known depth, is acceptable.

### inline

Do not mark a function `inline` to make it faster unless a benchmark shows that it does. The optimizer already inlines where it helps.

Use `inline fn`, `inline for` and `inline while` when the semantics require them: to unroll a loop over a compile-time list, such as the fields of a struct, or so that compile-time-known arguments produce compile-time-known results.

## comptime and Generics

Compile-time execution is one of Zig's great strengths and its easiest route to unreadable code. Use the simplest form that solves the problem: concrete types first, then explicit type parameters, and reflection last.

### Generic Types

Write a generic type as a function that takes `comptime` parameters and returns a `type`. Name it in `TitleCase`, keep its parameter list short, and bind `const Self = @This();` inside.

```zig
/// A fixed-capacity FIFO queue that never allocates.
pub fn BoundedQueue(comptime T: type, comptime capacity: usize) type {
    return struct {
        const Self = @This();

        items: [capacity]T,
        head: usize,
        len: usize,

        pub const empty: Self = .{ .items = undefined, .head = 0, .len = 0 };

        pub fn push(self: *Self, item: T) error{Full}!void {
            if (self.len == capacity) return error.Full;
            self.items[(self.head + self.len) % capacity] = item;
            self.len += 1;
        }
    };
}
```

### anytype

Avoid `anytype` parameters when a concrete type or an explicit `comptime T: type` parameter would do.

#### Definition

A parameter declared `anytype` takes its type from each call site. The function becomes a template that is instantiated separately for every argument type.

#### Pros

- It accepts any type that supports the operations the body uses, without an interface declaration.
- It is the only practical way to accept heterogeneous tuples, such as formatting arguments.

#### Cons

- The signature says nothing about what the argument must provide. The reader has to work it out from the body.
- Misuse produces errors deep inside the implementation, at the point of instantiation, rather than at the call.
- Every distinct argument type produces another copy of the code.
- It spreads: the 0.15 release notes cite generic readers and writers forcing `anytype` throughout calling code as a main reason for redesigning them ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)).

#### Decision

Prefer, in order: a concrete type; a pointer to a runtime interface such as `*std.Io.Writer`; an explicit `comptime T: type` parameter; and only then `anytype`.

When you do use `anytype`, document in the doc comment what the argument must support, and check it early with a clear `@compileError`, so that misuse fails at the call site.

### Reflection and Type Construction

Use compile-time reflection sparingly.

#### Definition

Reflection inspects types at compile time with `@typeInfo`, `@field`, `@hasDecl` and `inline for` over fields, and constructs new types with builtins such as `@Struct` and `@Enum`, which replaced `@Type` in 0.16 ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)).

#### Pros

- Serializers, formatters and similar code can handle every type without a separate macro language or code generator.
- The generated code costs nothing at runtime.

#### Cons

- Reflective code is hard to read: the logic is spread across type-level branches that run in the compiler.
- Errors in it surface as compile errors in unrelated-looking places.
- Tools, and people, cannot easily tell what code a reflective function produces for a given type.
- The implementation effectively becomes part of the interface.

#### Decision

Keep reflection in a small number of low-level libraries, where its cost is paid once and its benefit is shared by many users. When the number of types involved is small, write the code out by hand.

When you do use reflection:

- Hide it behind a simple, ordinary-looking API.
- Comment what the generated code does and roughly what it looks like for an example type.
- Treat compile errors as part of the user interface: reject unsupported types with an `@compileError` that names the type and the requirement.

```zig
pub fn hashStruct(value: anytype) u64 {
    const T = @TypeOf(value);
    if (@typeInfo(T) != .@"struct") {
        @compileError("hashStruct expects a struct, found " ++ @typeName(T));
    }
    ...
}
```

### Compile-Time Assertions

Assert relationships between compile-time constants in a `comptime` block. They cost nothing at runtime and catch configuration mistakes the moment they are made.

```zig
const page_size = 4096;
const entries_per_page = page_size / @sizeOf(Entry);

comptime {
    assert(entries_per_page >= 1);
    assert(page_size % @sizeOf(Entry) == 0);
}
```

### Conditional Compilation

Keep target- and option-specific code in one place. Switch on the target inside a single declaration rather than scattering checks through business logic, and reject unsupported targets with `@compileError`.

Because Zig compiles only the declarations a program references, declarations can be written unconditionally; the 0.15 release notes recommend this over conditional tricks, and warn that `@hasDecl`-based feature detection breaks when a declaration is a conditional compile error ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)). Pass build-time settings from `build.zig` as options rather than through environment checks in the code.

### Runtime Polymorphism

Pick the mechanism by how open the set of implementations is:

| Set of implementations | Mechanism |
| --- | --- |
| Known at compile time at each use | A generic function with a `comptime T: type` parameter |
| Closed and owned by you | A tagged union, with an exhaustive `switch` |
| Open to users of a library | An interface struct of `ptr: *anyopaque` and `vtable: *const VTable`, as `std.mem.Allocator` uses |

Prefer a tagged union when it fits. It is simpler, needs no pointer casts, and the compiler checks that every case is handled.

## Other Zig Features

### Switch Statements

When switching on an enum or tagged union that you own, list every tag and leave out the `else` prong, so that adding a tag is a compile error everywhere it matters. Group tags that share a body with commas.

An `else => unreachable` prong is a promise that the other values cannot occur. Make it only with a comment that says why.

```zig
switch (state) {
    .idle, .closed => return,
    .connecting => try finishHandshake(conn),
    .open => try flush(conn),
}
```

### Loops

- Iterate over slices with `for`, capturing the index when you need it: `for (items, 0..) |item, i|`. Iterate over a range with `for (0..n) |i|` rather than a `while` loop with a counter.
- Use `while` with a continue expression, `while (cond) : (i += 1)`, when the loop really is condition-driven.
- Break out of nested loops with a labeled `break`. Name labels in `snake_case` after what the loop does: `scan_rows:`.
- Give loops that process external input an upper bound (see [Bounded Resources](#mken6qvfhx4.38631)).

### Casts and Coercion

Prefer type coercion to cast builtins. Give the destination a type annotation, or use `@as(T, value)` inside an expression, and let the compiler check that the conversion is safe.

```zig
const total: u64 = small_count;          // Good: widening coercion.
const total = @as(u64, small_count);     // Good: same, inside an expression.
```

When coercion cannot express the conversion, use the narrowest builtin that does:

| Builtin | Use it to | Notes |
| --- | --- | --- |
| `@intCast` | Narrow an integer whose range is known | Checked in safe builds. If the range is not known, use `std.math.cast`. |
| `@truncate` | Deliberately discard high bits | Comment why the lost bits do not matter. |
| `@floatFromInt` | Convert an integer to a float |  |
| `@floor`, `@ceil`, `@round`, `@trunc` | Convert a float to an integer | Since 0.16; `@intFromFloat` is deprecated. |
| `@backingInt`, `@fromBackingInt` | Convert between an enum and its integer | Since 0.17; replace `@intFromEnum` and `@enumFromInt`. |
| `@bitCast` | Reinterpret a value as another type of the same size | 0.17 redefined it on logical bits and forbids it on `extern` types. |
| `@ptrCast`, `@alignCast` | Reinterpret a pointer | Restricted: see below. |
| `@constCast`, `@volatileCast` | Drop a qualifier | Almost never correct. |

Sources: [0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html), [0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html).

Every `@ptrCast`, `@alignCast`, `@bitCast`, `@constCast` and `@volatileCast` needs a comment that explains why the result is valid. Keep such casts inside small, well-tested functions rather than spread through business logic. Note that the meaning of `@bitCast` on arrays and vectors changed in 0.17 without a compile error, so review existing uses when upgrading ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)).

### Runtime Safety

Do not disable runtime safety with `@setRuntimeSafety(false)` unless a benchmark shows that a specific hot path needs it. Disable it in the smallest block possible, and say in a comment which benchmark justifies it and why the code is correct without the checks.

Safety checks are what turn Illegal Behavior into a panic instead of silent corruption ([Illegal Behavior](https://ziglang.org/documentation/0.17.0/#Illegal-Behavior)). Run tests and CI with safety enabled. For applications, prefer a safe release build, and choose a build mode without safety only when measurements require it. The language reference notes that `@setRuntimeSafety` is expected to be replaced by `@optimizeFor`.

### C Interop

Wrap every C library in a Zig module that presents an idiomatic API: slices instead of pointer and length pairs, error unions instead of status codes, explicit allocators instead of `malloc`. Do not let C types such as `[*c]T` or `c_int` leak into the rest of the program.

- `@cImport` was removed in 0.17. Translate C headers through the build system, using the translate-c package, and import the result as a module ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)).
- Convert C error codes to Zig errors at the boundary, in one place.
- Keep C names for `extern` and `export` declarations. This is an allowed exception to the naming rules.

### Inline Assembly and Nonstandard Code

Prefer builtins and the standard library, such as atomics and `@prefetch`, to inline assembly. When assembly is unavoidable, put it in a small, target-specific function with a comment that explains what it does and why no portable alternative exists.

### Concurrency

Since 0.16, concurrency goes through `std.Io` as well. Synchronization primitives moved there, as `Io.Mutex` for example, and `Thread.Pool` was removed; tasks are started with `io.async`, or with `io.concurrent` when real parallelism is required ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)).

- Library code does not create threads. It uses the `Io` it is given, so the caller decides how work is scheduled.
- Document the thread-safety of every type in its `//!` or `///` comment: safe to share, safe to move between threads, or neither.
- Use `std.atomic.Value` for atomics, state the memory ordering explicitly on each operation, and comment why the ordering is sufficient.

### Strings and Formatting

Strings are byte slices, `[]const u8`, and are assumed to hold UTF-8. Use the functions in `std.mem` and `std.unicode` rather than writing byte loops.

Build strings with `std.fmt` and writers, not by concatenating pieces. The `++` operator works only on compile-time-known values; use it for constants.

Give a type a `format` method only if the type represents a value, and write out the value a user would expect to see, not its internals. For debugging output, add a separately named method. Since 0.15, a `format` method is called through the `{f}` specifier and takes only a writer; alternative renderings belong in separate functions ([0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html)).

### Logging

Use `std.log`, with a scope per module, for diagnostic output:

```zig
const log = std.log.scoped(.http_server);

log.warn("dropping connection from {f}: {s}", .{ address, @errorName(err) });
```

`std.debug.print` is for temporary debugging. Do not commit it outside tests and small tools.

## Testing

Zig's test framework is built into the language: `test` declarations sit beside the code they test and run with `zig build test` or `zig test`. Use it for all unit tests.

### Where Tests Live

Put unit tests in the same file as the code they test, after all other declarations. Tests in the same file can reach private declarations, so nothing needs to be made `pub` for them.

A test declaration is compiled only if its file is referenced, so the root file of each module must reference every file whose tests should run:

```zig
test {
    _ = @import("Tokenizer.zig");
    _ = @import("Parser.zig");
}
```

Put integration tests that exercise a whole program or several modules in their own files, run through a separate step in `build.zig`.

### Naming Tests

Name a test with a string that states the behavior it checks, as a sentence fragment: `test "parse rejects a header without a colon"`. Use an identifier name only for a doctest that demonstrates a declaration (see [Doctests](#mken6qvfhx4.24632)).

Reserve unnamed tests for referencing other files, as above. The language reference notes that unnamed tests always run and are never filtered out ([Zig Test](https://ziglang.org/documentation/0.17.0/#Zig-Test)).

### Allocation in Tests

Allocate with `std.testing.allocator` in every test that allocates. The test runner then reports each leak with a stack trace and fails the run ([Zig Test](https://ziglang.org/documentation/0.17.0/#Zig-Test)).

Test out-of-memory handling for code that allocates in more than one place, using `std.testing.FailingAllocator` or `std.testing.checkAllAllocationFailures`. Error paths that are never run are where `errdefer` mistakes hide.

### Checking Results

Use the most specific `std.testing` function available, so that a failure prints the values involved: `expectEqual`, `expectEqualStrings`, `expectEqualSlices`, `expectError`. Pass the expected value first.

```zig
test "parsePort accepts the maximum port" {
    try std.testing.expectEqual(65535, try parsePort("65535"));
}

test "parsePort rejects values above the maximum" {
    try std.testing.expectError(error.Overflow, parsePort("65536"));
}
```

```zig
// Bad: on failure this prints only that the condition was false.
try std.testing.expect((try parsePort("65535")) == 65535);
```

### Skipping and Disabling Tests

To skip a test, return `error.SkipZigTest` with a comment that gives the reason and an issue number. The runner counts skipped tests in its summary, so they stay visible ([Zig Test](https://ziglang.org/documentation/0.17.0/#Zig-Test)). Never comment a test out.

```zig
test "rename across devices" {
    // TODO(#2210): Needs a second mounted filesystem in CI.
    return error.SkipZigTest;
}
```

### Determinism and Fuzzing

Tests must not depend on the network, the wall clock, the order in which tests run, or files outside the repository. Because I/O goes through an `Io` parameter, a test can supply an implementation that fails or behaves predictably.

Code that parses untrusted input, such as decoders and protocol handlers, should also have a fuzz test using the toolchain's built-in fuzzer, which continues to improve with each release ([0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)).

## Build System and Packages

### build.zig

`build.zig` is Zig code and follows this guide. Keep it declarative: it describes modules, artifacts, options and steps, and the build runner decides what to execute.

Since 0.17 the build system runs configuration and execution as separate processes and exposes the build graph to editors through a Build Server Protocol ([0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html)). Logic that inspects the outside world while configuring, such as reading files or querying the network, works against that design. Put it in a build step instead.

- Use `b.standardTargetOptions` and `b.standardOptimizeOption`, so that every project accepts the same `-Dtarget` and `-Doptimize` flags.
- Declare project-specific settings with `b.option`, always with a description, and pass them to the code through an options module rather than environment variables.
- Provide a `test` step that runs every test in the project. CI runs `zig fmt --check` and `zig build test`, and nothing else should be needed to check a change.
- Generate code in a build step instead of checking generated files into the repository.

### build.zig.zon

Every package has a `build.zig.zon` manifest. Fill it in as follows ([build.zig.zon](https://github.com/ziglang/zig/blob/master/doc/build.zig.zon.md)):

| Field | Rule |
| --- | --- |
| `name` | An enum literal that is a valid identifier. Do not include "zig", which is redundant. |
| `version` | A semantic version. Bump it with every release of the package. |
| `fingerprint` | Generated by the toolchain when the package is created. Never edit it. Regenerate it only when forking a project whose upstream is still maintained. |
| `minimum_zig_version` | The Zig version the project is pinned to (see [Zig Version](#mken6qvfhx4.4110)). |
| `dependencies` | Each entry has a `url` and `hash`, or a local `path`. Mark a dependency `lazy` when only some build configurations need it. |
| `paths` | List exactly the files and directories the package ships. Only these count toward its hash. |

```zig
.{
    .name = .tokenizer,
    .version = "1.4.0",
    .fingerprint = 0x9a3c5e7f1b2d4c68,
    .minimum_zig_version = "0.17.0",
    .dependencies = .{
        .zap = .{
            .url = "https://example.com/zap/archive/v0.9.2.tar.gz",
            .hash = "...", // Written by `zig fetch --save`.
        },
    },
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
        "LICENSE",
        "README.md",
    },
}
```

Add and update dependencies with `zig fetch --save` rather than editing hashes by hand. If you change a dependency's `url`, delete its old `hash`; otherwise Zig will expect the old contents at the new location.

### Third-Party Dependencies

Before adding a dependency, check whether the codebase already uses a package for the same problem, and use that one. Otherwise prefer, in this order: the Zig standard library, existing first-party code, and third-party packages.

Before adopting a third-party package, check its license, how actively it is maintained, and how quickly it follows new Zig releases. Every Zig release breaks some packages, and one slow dependency can block an entire codebase from upgrading.

## Exceptions to the Rules

The rules above are mandatory for new code. Like all good rules, they have exceptions.

### Existing Non-conformant Code

Code written before this guide, or by another team to other conventions, may not follow it. When modifying such code, you may follow its local conventions to stay consistent with the surrounding file. Bring a whole file up to this guide in a separate change, not mixed into a functional one, so that reviewers can tell the two apart.

If you are unsure how to handle a file, ask its owners.

### Code That Mirrors Something Else

Code that mirrors an external definition may follow that definition's conventions instead of these:

- Declarations bound to C, through `extern`, `export` or translated headers, keep their C names, casing and types at the boundary.
- Constants copied from a specification, such as `ENOENT` or register names from a datasheet, keep the specification's spelling, as the language reference allows.
- Generated code follows whatever its generator produces, provided the generator runs from `build.zig`.

The Zig code around such declarations, including the wrapper that exposes them, follows this guide.

### Waivers

Some rules exist mainly for consistency, and others protect correctness: the rules on `catch unreachable`, `undefined`, pointer casts and disabled runtime safety are in the second group. A waiver for a consistency rule needs a good reason and a reviewer's agreement. A waiver for a correctness rule needs the approval of your project leads, recorded in a comment at the point of use.

## When in Doubt: Be Consistent

Use common sense, and be consistent.

When you edit code, look at the code around it and match its style. If the surrounding code uses a particular import order or a particular pattern for options structs, use it too. The point of a style guide is a shared vocabulary, so that people can concentrate on what the code does rather than how it is written.

Consistency has limits. It breaks ties where there is no clear technical argument and no long-term direction, and it matters most within a single file. It is not a reason to keep writing an old style after a better one has been adopted, and in a language that changes as quickly as Zig, the codebase should keep moving toward current idioms.

## Sources

The rules in this guide draw on the following. Version-specific facts were checked against the Zig 0.17.0 documentation and release notes.

| Source | Used for |
| --- | --- |
| [Zig Language Reference 0.17.0](https://ziglang.org/documentation/0.17.0/) | Style Guide (naming, whitespace, doc comments, source encoding), Zen, comments, doctests, test runner, errors, `unreachable`, Illegal Behavior, choosing an allocator, ownership and lifetime |
| [Zig Language Reference 0.16.0](https://ziglang.org/documentation/0.16.0/) | Style Guide wording on redundant names, cross-checked against 0.17.0 |
| [Zig 0.17.0 release notes](https://ziglang.org/download/0.17.0/release-notes.html) | `@bitCast` redefinition, `@cImport` removal, `std.lang` and enum tag renames, `SafeAllocator`, removal of `errdefer` captures, build system split |
| [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html) | I/O as an interface, concurrency primitives in `std.Io`, cast builtins, `@Type` replacements, returning addresses of locals |
| [Zig 0.15.1 release notes](https://ziglang.org/download/0.15.1/release-notes.html) | Removal of `usingnamespace` and `async`, unmanaged containers, the reader and writer redesign, `{f}` format methods, `undefined` and float literal rules |
| [build.zig.zon documentation](https://github.com/ziglang/zig/blob/master/doc/build.zig.zon.md) | Package manifest fields |
| [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) (TigerBeetle) | Assertion density, units-last naming, explicit options, bounded resources, function length |
| [Google's C++, Shell and Rust style guides](https://google.github.io/styleguide/) | Structure of this guide, the goals, and rules adapted to Zig: comments, TODOs, options structs, enums over bools, structs over tuples, exceptions and consistency |
