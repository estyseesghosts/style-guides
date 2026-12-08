---
name: python-style
description: Write and review Python (.py) code in this repository's
    style, distilled from python-style-guide.md and README.md: imports,
    naming, docstrings, exceptions, resources, typing, and formatting.
    Use for Python modules, scripts, tests, and refactors.
---

# Python Style

Write Python that is clear before it is clever: explicit contracts,
visible error and resource handling, and names and docstrings that let
a caller use the code without reading its body. The full rulebook is
`python-style-guide.md` at the repo root; `README.md` supplies the
repo-wide review standard.

## When to use this skill

*   Writing, reviewing, or refactoring Python in `.py` files:
    modules, packages, scripts, and tests.
*   Deciding imports, naming, docstrings, exceptions, string and
    logging calls, resource cleanup, or type annotations.
*   Adding a public API, a module, or an executable entry point.

## When not to use this skill

*   Other languages: use that language's skill plus `README.md`
    instead. Consistency with surrounding Python code is part 4 of
    the guide; it never overrides a correctness rule below.
*   Vendored third-party code. Do not restyle code you do not own to
    this guide; apply the guide to first-party code.

## Prerequisites

*   `README.md` read in full first (it applies to every language),
    then `python-style-guide.md`, at least the sections your change
    touches.
*   The project's supported Python versions, from its configuration
    (`pyproject.toml`, setup metadata, or CI). Establish them before
    using version-gated syntax: `X | Y` unions need 3.10+, and
    `from __future__ import annotations` defers annotation evaluation
    on older versions.
*   The project's configured checks, if it has them: `pylint` with
    its `pylintrc`, a type checker (the guide names `pyrefly`), and
    Black or Pyink formatting. None is assumed installed; check
    availability and version before running it, and report a check
    you could not run as a gap, never as a pass. Stdlib compile
    checking needs nothing beyond `python3`.

## Workflow

1.  Read `README.md`, then the relevant `python-style-guide.md`
    sections. Establish the contract first: callers, public API,
    supported versions, failure behavior, and the local style of the
    file you are editing. Look at the surrounding code and match it
    where the guide leaves a choice open.
2.  Shape the file and imports. The file opens with its license
    boilerplate and a module docstring (contents and usage). Imports
    sit at the top, after module comments and the docstring and
    before module globals: `__future__` imports, then standard
    library, third-party, and first-party packages, sorted
    lexicographically by full path (case-insensitive) within each
    group, one import per line. Import packages and modules, not
    individual classes or functions, by their full package path;
    never use relative imports. `from typing import ...` and
    `from collections.abc import ...` are exempt: import the symbol,
    and several typing symbols may share one line.
3.  Write the code to the defaults in Best practices. Keep functions
    small and focused (past about 40 lines, consider splitting; there
    is no hard limit), validate preconditions by raising, and manage
    every file, socket, and similar resource with `with`.
4.  Format mechanically, or with the project's Black/Pyink setup:
    maximum 80 columns (exceptions: long imports, URLs, pathnames, or
    long flags in comments, whitespace-free string constants, and
    `pylint: disable` comments; a docstring summary line never
    exceeds 80), implicit line joining inside brackets instead of
    backslashes, 4-space indentation with no tabs, two blank lines
    between top-level definitions and one between methods, no
    trailing whitespace, no semicolons, one statement per line.
5.  Verify, and say exactly what ran:

    ```sh
    python3 -m py_compile path/to/file.py
    ```

    `py_compile` proves syntax only. Also run the project's
    configured lint, type-check, format check, and tests when they
    exist. If `pylint` is configured, run it; suppress a warning only
    with its symbolic name (`# pylint: disable=invalid-name`) plus a
    reason when the name does not explain itself, so suppressions
    stay searchable. Run the relevant tests and keep a regression
    test that fails on the original bug.
6.  Review last, in `README.md` order: correctness, safety, design,
    changeability, verification, readability, consistency.

## Examples

A complete, runnable module: module docstring, typed public
function, `None` checked explicitly (an empty mapping is false but
valid input here, so it returns `()` instead of raising), a
precondition raised as `ValueError` rather than asserted, an
f-string, and a `main()` behind the `__name__` guard so importing
the module does nothing. Run it with `python3 example.py`; it prints
`pears: 5`, `apples: 2`, `figs: 2`.

```python
"""Formats item counts for display, one line per item."""

from __future__ import annotations

from collections.abc import Mapping


def format_counts(
    counts: Mapping[str, int] | None = None,
) -> tuple[str, ...]:
    """Formats counts sorted by value descending, then name.

    Args:
        counts: Item names mapped to their counts.

    Returns:
        One ``"name: count"`` line per item, or an empty tuple for
        an empty mapping.

    Raises:
        ValueError: If ``counts`` is ``None``.
    """
    if counts is None:
        raise ValueError("counts must be provided, not None.")
    if not counts:
        return ()
    names = sorted(counts, key=lambda name: (-counts[name], name))
    return tuple(f"{name}: {counts[name]}" for name in names)


def main() -> None:
    """Prints the formatted counts for a fixed sample."""
    for line in format_counts({"figs": 2, "apples": 2, "pears": 5}):
        print(line)


if __name__ == "__main__":
    main()
```

## Common pitfalls

❌ **Don't** use a mutable default (`def f(items=[])`). Defaults are
evaluated once, so every call shares (and can mutate) the same list.
✅ **Do** default to `None` and create the object inside, or use an
immutable empty tuple where a sequence default is genuinely enough.

❌ **Don't** collapse distinct values with implicit false:
`x = x or []`, `if foo == False:`, or `if len(seq) == 0:`.
✅ **Do** write `if x is None:` for `None`, `if not x:` for booleans
and empty sequences, and compare a known integer against `0`
explicitly only where implicit false risks treating `None` as zero.

❌ **Don't** guard preconditions with `assert`. Assertions are not
guaranteed to run and must be removable without breaking the code;
the code after them must not depend on them.
✅ **Do** raise `ValueError` (or a specific built-in) for a violated
precondition. Reserve `assert` for internal invariants, and in
pytest-based tests for verifying expectations.

❌ **Don't** write bare `except:` or catch `Exception` broadly, or wrap
a large block in `try`. That catches misspelled names, `SystemExit`,
and interrupts, and hides the line that actually failed.
✅ **Do** catch the specific exception the contract names, keep the
`try` body to the calls that can raise it, and use `finally` for
cleanup. Catch broadly only to re-raise, or at an outermost isolation
point where the failure is recorded instead of propagated.

❌ **Don't** leave files, sockets, or connections to garbage
collection or `__del__`. Finalization timing is not guaranteed, and
stray references keep resources alive past their logical end.
✅ **Do** use `with` (or `contextlib.closing` where `with` is
unsupported), and document the lifetime explicitly in the rare cases
where context management is infeasible.

❌ **Don't** format by concatenation (`'name: ' + name`), accumulate a
string with `+=` in a loop, or pass an f-string as a logging pattern.
✅ **Do** use one f-string, `%`, or `.format` call; build strings in a
list and `''.join` them (or use `io.StringIO`); and call loggers with
a literal pattern plus arguments, `logger.info('name: %s', name)`, so
disabled logging never pays to render the message.

❌ **Don't** reach for power features — metaclasses, import hacks,
dynamic inheritance, object reparenting, reflection tricks — because
they are compact. Code that uses them is harder to read, test, and
debug on every later visit.
✅ **Do** write the straightforward version. Using standard-library
machinery that internally relies on them (`abc.ABCMeta`,
`dataclasses`, `enum`) is fine.

## Best practices

*   Naming (PEP 8): modules, packages, and files `lower_with_under`
    with a `.py` extension and no dashes; classes and exceptions
    `CapWords` (capitalize acronyms fully: `HTTPServerError`);
    functions, methods, parameters, and locals `lower_with_under`;
    constants `CAPS_WITH_UNDER`. Be descriptive: no ambiguous
    abbreviations, no letter deletion, no type in the name
    (`id_to_name_dict`). Single-character names only for counters and
    iterators (`i`, `j`, `k`, `v`), `e` in `except`, `f` for a file
    handle, unconstrained `_T`/`_P`, or established mathematical
    notation (cite the source and use a narrowly scoped
    `pylint: disable=invalid-name`). Prefix internal names with one
    `_`; avoid double-underscore `__attr` names (mangling is not
    privacy). Exceptions end in `Error`, inherit a built-in, and do
    not stutter (`foo.FooError`).
*   Imports: `import x` for packages and modules; alias with
    `from x import y as z` only on a name collision, an inconvenient
    name, or a generic name, and with `import y as z` only for a
    standard abbreviation (`import numpy as np`). Full package paths
    only — never assume the main file's directory is on `sys.path`.
*   Docstrings: `"""` format; one-line summary of at most 80
    characters ending in `.`, `?`, or `!`, a blank line, then detail
    at the same indent. A docstring is mandatory for public,
    nontrivial, or non-obvious functions, and must let a caller call
    the function without reading its body: `Args:`, `Returns:` (or
    `Yields:` for generators), and `Raises:` sections with a
    consistent 2- or 4-space hanging indent, describing semantics,
    side effects, and behavior after decoration — not implementation
    detail. Class docstrings state what an instance represents, with
    an `Attributes:` section for public attributes. Omit docstrings
    that only repeat the name (test modules and methods included);
    an `@override` method needs none unless it refines the contract.
*   Comments explain why: tricky operations, invariants, and
    surprises, with at least two spaces before an inline `#` and
    proper spelling, capitalization, and punctuation. Never narrate
    obvious code. Format deferred work as
    `# TODO(bug-or-link): explanation`, with a specific date or event
    when the trigger is temporal; never `# TODO(person):`.
*   Exceptions: built-ins first (`ValueError` for a violated
    precondition); custom exceptions inherit an existing class and
    end in `Error`. Error messages must match the actual condition,
    keep interpolated values identifiable (`f'Not a probability:
    {p=}'`), and stay greppable. Do not document exceptions raised
    for violating the documented API itself.
*   State and scoping: avoid mutable global state. If it is truly
    warranted, keep it module-level or a class attribute, `_`-prefixed,
    reachable only through public functions or methods, with the
    reason in a comment or linked doc. Module constants are
    encouraged. Nested functions are for closing over a local (not
    `self`/`cls`); hide utilities with a module-level `_name` so tests
    can reach them, not by nesting.
*   Iteration and comprehensions: use default iterators and
    membership (`for k in d`, `d.items()`, `for line in f`, `x in
    seq`) over `.keys()`/`readlines()` equivalents, and never mutate
    a container while iterating it. Comprehensions and generator
    expressions allow one `for` and one `if`; readability beats
    conciseness — use a loop when a second clause tempts you. Prefer
    generators over building lists to save memory, document them with
    `Yields:`, and force cleanup of expensive resources. Lambdas are
    one-liners only (past roughly 60-80 characters, write a nested
    `def`); prefer `operator` functions such as `operator.mul` over
    `lambda x, y: x * y`, and generator expressions over
    `map`/`filter` with a lambda.
*   Booleans and expressions: prefer parentheses sparingly — none
    around `if`/`while` conditions or single return values, except
    for line joining or a one-tuple. Conditional expressions are for
    simple cases with each part fitting on one line; otherwise write
    the `if` statement. Prefer an early return over nesting the
    normal path.
*   Properties, accessors, and decorators: a property or
    getter/setter pair must do cheap, unsurprising, trivial work —
    if it only forwards to a private attribute, make the attribute
    public instead. Use `@property`, never a hand-built descriptor.
    Decorators need a clear advantage, tests, a docstring saying the
    function is a decorator, and no external dependencies, because
    they run at import time. Never use `staticmethod` (write a module
    function); use `classmethod` only for a named constructor or a
    routine that mutates necessary process-wide state.
*   Threading: do not rely on builtin atomicity (`__hash__`/`__eq__`
    can break it). Communicate with `queue.Queue` where possible;
    otherwise prefer `threading.Condition` over raw locks.
*   Typing: annotate public APIs and type-check the code with the
    project's checker (the guide names `pyrefly`); annotate
    error-prone or hard-to-read code first, and record what blocks
    adoption with a `TODO` where a project cannot adopt it yet. Write
    `X | None` explicitly, never an implicit `Optional`; specify
    generic parameters (`Sequence[int]`, or a `TypeVar` over `Any`);
    prefer abstract containers (`collections.abc.Sequence`) in
    signatures and builtin generics (`list[int]`, `tuple[int, ...]`)
    over `typing.List`/`Tuple`; use `str` for text, `bytes` for
    binary, never `typing.Text`. Do not annotate `self`, `cls`, or
    `__init__`'s return unless `Self` is genuinely needed. Declare
    aliases as `Name: TypeAlias = ...` (CapWords, `_Name` if
    module-private). Conditional `TYPE_CHECKING` imports are a last
    resort for typing-only names, quoted forward references included;
    a typing-only circular import is a smell — refactor, or alias the
    name to `Any`. Add no new `# type:` comments; silence a specific
    checker error narrowly (`# type: ignore`, `# pyrefly:
    ignore[code]`) instead of disabling a file.
*   Strings: pick one quote character per file (the other is fine to
    avoid escapes), `"""` for multiline strings and always for
    docstrings, and concatenated literals or `textwrap.dedent` where
    embedded indentation would corrupt the string.
*   Entry points: modules must be importable, so put executable logic
    in `main()` behind `if __name__ == "__main__":`, and keep
    top-level code — calls, constructions, decorator side effects —
    from running at import time. Use the shebang
    `#!/usr/bin/env python3` only on the main file of a program meant
    to be executed directly.
*   Consistency is the final rule: match the file's existing style on
    choices the guide leaves open (docstring voice, hanging indent,
    quote character), but do not use local consistency to preserve a
    style the guide has superseded.

## Reference files

*   `python-style-guide.md` (repo root) — the full Google Python
    Style Guide this skill distills: language rules, style rules,
    naming table, and typing guidance. Read the sections your change
    touches before designing a public API.
*   `README.md` (repo root) — the repo-wide review standard:
    priority order, contract-first analysis, and finding format.
*   `markdown-style-guide.md` — formatting rules for Markdown files
    written while working on this repo, this skill included.
