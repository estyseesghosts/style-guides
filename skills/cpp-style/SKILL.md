---
name: cpp-style
description: Review, write, and refactor C++ code in this repo's style: .cc/.h files, headers and includes, namespaces, naming, formatting, ownership/RAII, and error handling. Use when writing, reviewing, or refactoring C++ (.cpp/.hpp/.cc/.h) code or checking it against the Google-derived C++ style guide.
---

# C++ Style

Write and review C++20 code following Google's C++ Style Guide as distilled
in `cpp-style-guide.md`, under the repo-wide standard in `README.md`:
correctness first, contract before judgment, no hidden side effects.

## When to use this skill

*   Writing new C++ (`.cc`/`.h`, also `.cpp`/`.hpp`) or a new class, function,
    or header in this repo's style.
*   Reviewing or refactoring C++: headers, includes, namespaces, ownership,
    error paths, naming, formatting, or API shape.

## When not to use this skill

*   Plain C: use the `c-style` skill. The naming, ownership, and class rules
    here are C++ conventions that do not apply to C.
*   Code under another documented style (its own project guide, or
    Windows-specific conventions): follow the local rules instead.

## Prerequisites

*   A C++20 compiler. The guide targets C++20: no C++23 features, no
    nonstandard extensions. Check with `c++ --version` (or `g++`/`clang++`).
*   `cpplint.py` for style checks, if the project provides it; the guide
    links it at
    https://raw.githubusercontent.com/cpplint/cpplint/HEAD/cpplint.py
*   The project's build system and tests, if any. Use its flags, not new ones.

## Workflow

1.  Read `README.md` and the relevant parts of `cpp-style-guide.md`. Establish
    the contract first: callers, platform, language version, dependents. Do
    not judge a diff in isolation.
2.  Match existing code that follows the guide. For older code, keep local
    consistency on untouched lines, fix violations you touch, and do not
    reformat unrelated code.
3.  Trace one normal path, one boundary case, and one failure path. Name the
    owner of every resource and state, and check cleanup on success, failure,
    and early return.
4.  Change one class or function at a time, keeping functions short.
5.  Compile with warnings visible, adapting files and include paths:

    ```bash
    c++ -std=c++20 -Wall -Wextra -Werror -pedantic \
        -I. main.cc url_table.cc -o demo
    ```

6.  Run `cpplint.py` on changed files if available, then the project's tests.
7.  Report findings with evidence: location, trigger, expected vs. actual,
    smallest fix. Separate confirmed bugs from risks and style by severity.

## Examples

A minimal class in the guide's style: self-contained guarded header,
include-what-you-use, a namespace, deleted copy operations, `nullptr` return.
Save as `url_table.h`:

```cpp
#ifndef TEXTSNIPPET_URL_TABLE_H_
#define TEXTSNIPPET_URL_TABLE_H_

#include <cstdint>
#include <string>
#include <string_view>

namespace textsnippet {

// Maps URL paths to the page text stored for each path.
class UrlTable {
 public:
  UrlTable() = default;
  UrlTable(const UrlTable&) = delete;
  UrlTable& operator=(const UrlTable&) = delete;

  // Adds `text` for `path`, replacing any previous entry for it.
  void AddEntry(std::string_view path, std::string text);

  // Returns the text for `path`, or nullptr if there is none. Valid until
  // the next mutating call.
  const std::string* Find(std::string_view path) const;

  int64_t Size() const { return size_; }

 private:
  std::string path_;
  std::string page_text_;
  int64_t size_ = 0;
};

}  // namespace textsnippet

#endif  // TEXTSNIPPET_URL_TABLE_H_
```

Implementation in `url_table.cc`; `main()` in `main.cc` uses an
internal-linkage helper:

```cpp
#include "url_table.h"

#include <string>
#include <string_view>

namespace textsnippet {

void UrlTable::AddEntry(std::string_view path, std::string text) {
  path_ = std::string(path);
  page_text_ = std::move(text);
  ++size_;
}

const std::string* UrlTable::Find(std::string_view path) const {
  return path == path_ ? &page_text_ : nullptr;
}

}  // namespace textsnippet
```

```cpp
#include "url_table.h"

#include <iostream>
#include <string>

namespace {

void Use(const std::string& text) { std::cout << text << '\n'; }

}  // namespace

int main() {
  textsnippet::UrlTable table;
  table.AddEntry("/index", "hello");
  if (const std::string* text = table.Find("/index")) {
    Use(*text);
    return 0;
  }
  std::cerr << "missing entry\n";
  return 1;
}
```

Compile and run the three files from their directory with the step-5 command
plus `./demo`. Expected output: `hello` (exit 0).

## Common pitfalls

❌ **Don't** rely on transitive includes or `using namespace` in headers.
✅ **Do** include what you use, directly, in every file.

❌ **Don't** use raw `new`/`delete`, `std::auto_ptr`, or default shared
ownership.
✅ **Do** keep one fixed owner per allocation; transfer with
`std::unique_ptr`; use `std::shared_ptr` only with a documented reason.

❌ **Don't** throw exceptions (or use `std::exception_ptr`) for ordinary
failures.
✅ **Do** signal failure with return values or status objects; terminate only
for genuinely unrecoverable states.

❌ **Don't** define implicit conversions, or objects needing a separate
`Init()` before use, or call virtual functions from constructors.
✅ **Do** mark single-argument constructors `explicit`; make constructors
establish a valid object, or use a factory function when construction fails.

❌ **Don't** keep mutable globals or non-trivially-destructible statics.
✅ **Do** prefer `constexpr`/`constinit` constants and function-local statics.

❌ **Don't** use C-style casts or `NULL` for pointers.
✅ **Do** use `nullptr` and `static_cast` (braced init for arithmetic).

❌ **Don't** forward-declare other projects' types to avoid an include.
✅ **Do** include the header; forward-declare only your own types, sparingly.

## Best practices

### Files, headers, and includes

*   Pair each `.cc` with a `.h` (exceptions: tests, `main()`-only files).
    Lowercase filenames with `_` or `-`; sources `.cc`, headers `.h`.
*   Keep headers self-contained; guard with `<PROJECT>_<PATH>_<FILE>_H_`.
*   Order includes: related header, C system, C++ standard library, other
    libraries, project headers. Blank line between groups; alphabetical
    within. Angle brackets only for system/standard headers.
*   Define in a header only short functions (about 10 lines or fewer);
    longer bodies go in the `.cc`. Never declare anything in namespace `std`.

### Scoping and namespaces

*   Wrap each file in a named namespace after includes; do not indent its
    contents; close with `}  // namespace name`.
*   Never `using namespace`. `using` declarations belong in `.cc` files and
    function bodies, not headers.
*   Give file-local code internal linkage (unnamed namespace or `static`) in
    `.cc` files only. Prefer free functions in a namespace over
    static-member-only classes.

### Naming

*   Types, enums, type parameters: `PascalCase`, no underscores.
*   Variables and parameters: `snake_case`; class members add a trailing
    underscore (`table_name_`), struct members do not.
*   Program-duration constants and enumerators: `kMixedCase`. Functions:
    `PascalCase`, except variable-like accessors (`count()`, `set_count()`).
*   Spell names out for a new reader; abbreviate only universal terms.

### Classes and functions

*   `struct` only for passive data with public fields and no invariants;
    otherwise `class` with private data members.
*   Order: `public`, `protected`, `private` (labels indented one space);
    types, constants, factories, constructors, destructor, functions, data.
*   State copy/move semantics explicitly (`= default`/`= delete`). Prefer
    composition; inheritance is `public` with one of `override`/`final`.
*   Prefer return values over output parameters; inputs before outputs.
    Keep functions focused (reconsider past about 40 lines); declare locals
    in narrow scope, initialized at declaration.
*   Use `auto` only where clearer or safer (obvious `make_unique`, iterators);
    never `auto` parameters in non-lambda functions.

### Types, ownership, and errors

*   Use `int` normally; exact-width types (`int64_t`) when size matters.
    Avoid unsigned merely to claim non-negativity; assert instead.
*   Mark read-only parameters and methods `const`; `constexpr` for true
    constants, `constinit` for namespace-scope `thread_local`.
*   Avoid RTTI in production code; prefer virtual methods or double dispatch.
*   Prefix `++i`/`--i` when the old value is unused; `sizeof(variable)` over
    `sizeof(type)` for a specific variable.
*   Avoid macros (prefer inline functions, enums, `const`); prefix exported
    ones with the project name. No C++20 modules, user-defined literals,
    nonstandard extensions, `<filesystem>`, `<ratio>`, or `<cfenv>`.
*   Prefer `requires(...)` constraints over heavy template metaprogramming;
    coroutines only via project-approved libraries.

### Formatting and comments

*   Two-space indent, spaces only, at most 80 columns. Braces around every
    controlled statement; space before `{`, none inside `()`.
*   Attach `*`/`&` to the type (`char* c`, `const std::string& str`).
    Preprocessor directives start at column 0.
*   `//` comments; document contracts at declarations (nullability, lifetime,
    ownership, thread-safety) and *why* at definitions. Comment every global
    and nontrivial class. `TODO(identifier):` needs a concrete condition.
*   Use inclusive language in names and comments.

## Reference files

*   `cpp-style-guide.md` - Full Google-derived C++ guide this skill distills;
    read the relevant section before overriding any rule here.
*   `README.md` - Repo-wide review standard: contract, severity, finding
    format.
*   `skills/TEMPLATE.md` - Skeleton this skill follows.
*   `markdown-style-guide.md` - Markdown formatting rules for this repo.
