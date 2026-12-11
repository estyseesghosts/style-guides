---
name: common-lisp-style
description: Write and review Common Lisp in this repo's style: .lisp files, packages, naming, formatting, docstrings, conditions, macros, and data structures. Use when writing, reviewing, or refactoring Common Lisp (.lisp) code or checking it against the Google-derived Lisp style guide.
---

# Common Lisp Style

Write and review Common Lisp following the Google-derived guide in
`lisp-style-guide.md`, under the repo-wide standard in `README.md`:
correctness first, contract before judgment, mostly functional style, and
style violations fixed only in code you touch.

## When to use this skill

*   Writing new Common Lisp (`.lisp`) files, packages, or ASDF systems.
*   Reviewing or refactoring Lisp: packages, naming, docstrings, conditions,
    macros, iteration, or data-structure choices.
*   Deciding between lists, arrays, structures, classes, or multiple values.

## When not to use this skill

*   Other Lisps (Clojure, Scheme, Emacs Lisp) or non-Lisp languages: use
    that language's skill and guide instead.
*   Code under another documented style (its own project guide): follow the
    local rules; this guide is the default, not a rewrite mandate.

## Prerequisites

*   A Common Lisp implementation, e.g. SBCL. Check with `sbcl --version`.
*   ASDF (bundled with SBCL) for systems; Quicklisp for third-party
    dependencies, if the project uses them.
*   An editor with SLIME/`cl-indent` so indentation matches the guide; keep
    `indent-tabs-mode` off (spaces, never tabs).
*   The project's build and test commands, if any. Use its flags, not new ones.

## Workflow

1.  Read `README.md` and the relevant parts of `lisp-style-guide.md`.
    Establish the contract first: callers, library vs. application, and the
    package and assignment conventions already used in the package.
2.  Match existing code that follows the guide. Fix violations as you go in
    code you touch; never do mass style fixes without coordinating first.
3.  Write code per the rules below. Keep top-level forms focused; reconsider
    any function or macro past about 40 lines.
4.  Trace one normal path, one boundary case, and one failure path. Check
    that every signaled condition is documented in its function's contract
    and that `unwind-protect` cleanup never signals.
5.  Compile and load with warnings visible, adapting names to the project:

    ```bash
    sbcl --noinform --non-interactive --eval '(asdf:load-system :my-system)'
    ```

    For a single file without ASDF, load or compile it directly:

    ```bash
    sbcl --noinform --non-interactive --load my-file.lisp
    ```

6.  Run the project's tests. A passing load is supporting evidence, not
    complete verification.
7.  Report findings with evidence: location, trigger, expected vs. actual,
    smallest fix. Classify severity (P0-P3) per `README.md` section 17.

## Examples

A minimal, runnable file in the guide's style: a `;;;` header,
`in-package`, docstrings stating contracts, kebab-case names, an explicit
condition type that is exported so callers can catch it, `dolist` over
`loop`, and `assert` used only for an internal invariant. It uses no
third-party libraries, so it runs on any conforming Common Lisp
implementation. Save as `word-count.lisp`:

```lisp
;;;; Word-frequency counting for small text corpora.

(defpackage #:word-count
  (:use #:cl)
  (:export #:empty-text-error
           #:count-words
           #:top-word))
(in-package #:word-count)

(define-condition empty-text-error (error)
  ()
  (:report (lambda (condition stream)
             (declare (ignore condition))
             (format stream "The text contained no countable words."))))

(defun whitespace-character-p (char)
  "Return T when CHAR is an ASCII whitespace character: space, tab, or
newline."
  (find char " \t\n"))

(defun normalize-word (word)
  "Return WORD downcased with surrounding punctuation removed, or NIL when
nothing remains. Punctuation is ASCII space, comma, period, colon, and
semicolon."
  (let ((trimmed (string-trim " ,.;:" (string-downcase word))))
    (unless (string= trimmed "")
      trimmed)))

(defun split-words (text)
  "Return the whitespace-separated words of TEXT as a list of strings."
  (loop :with end := 0
        :for start = (position-if-not #'whitespace-character-p text
                                      :start end)
        :while start
        :do (setf end (or (position-if #'whitespace-character-p text
                                       :start start)
                          (length text)))
        :collect (subseq text start end)))

(defun count-words (text)
  "Return a hash table mapping each normalized word of TEXT to the number
of its occurrences. Signals EMPTY-TEXT-ERROR when TEXT has no countable
words."
  (let ((counts (make-hash-table :test #'equal)))
    (dolist (raw-word (split-words text))
      (let ((word (normalize-word raw-word)))
        (when word
          (incf (gethash word counts 0)))))
    (unless (plusp (hash-table-count counts))
      (error 'empty-text-error))
    counts))

(defun top-word (counts)
  "Return the most frequent word in COUNTS, as produced by COUNT-WORDS.
An empty COUNTS is an internal bug, not invalid input, so it trips an
assertion."
  (assert (plusp (hash-table-count counts)))
  (loop :with best := nil
        :with best-count := 0
        :for word :being :the :hash-key :of counts
        :for count := (gethash word counts)
        :when (> count best-count)
          :do (setf best word
                    best-count count)
        :finally (return best)))
```

Run it from the file's directory:

```bash
sbcl --noinform --non-interactive --load word-count.lisp \
     --eval '(assert (= 2 (gethash "hello" (word-count:count-words "Hello, world! hello world."))))' \
     --eval '(assert (equal "world" (word-count:top-word (word-count:count-words "one world two world world"))))'
```

Expected: no output, exit 0.

## Common pitfalls

❌ **Don't** reformat or restyle code you are not otherwise changing.
✅ **Do** fix violations as you go in code your change already touches, and
split large style fixes into separate changes.

❌ **Don't** use `eval`, `intern`, or `unintern` at runtime, or read-time
`#.` with side effects.
✅ **Do** use `symbol-value`/`symbol-function` for runtime symbol access and
`string=`/`string-equal` instead of interning to compare; prefer
`eval-when`, `defconstant`, or `load-time-value` over `#.`.

❌ **Don't** use lists for heterogeneous records, random access, or large
sets.
✅ **Do** use `defstruct`/`defclass` for records, arrays with `aref` (or
hash tables) for random access, and tree-based collections for big sets.

❌ **Don't** `assert` on external or user input, or `error` with a bare
string.
✅ **Do** reserve `assert`, `check-type`, and `etypecase` for internal bugs,
and signal explicit condition types (`error 'my-error ...`) for bad input,
documenting them in the contract.

❌ **Don't** use `&allow-other-keys`, mix `&optional` with `&key` defaults,
or turn functions into macros for performance.
✅ **Do** `(declare (ignore ...))` unused arguments, and use
`(declaim (inline ...))` or compiler macros when profiling shows a need.

❌ **Don't** quote function designators (`'fun`) where a function object is
meant, and never use `ccase` or `ctypecase`.
✅ **Do** use `#'fun`, prefer `ecase`/`etypecase` over `case`/`typecase`,
and use `cond`/`case` instead of nested `if`.

❌ **Don't** use package nicknames, shadow `common-lisp` symbols, or reach
into another package with `::` in production code.
✅ **Do** prefer one package per file, `:import-from` over `:use`, and a
separate internal package for symbols shared with extenders.

❌ **Don't** write to `*standard-output*` or `*error-output*` in servers,
use `print-object` as a user interface, or chain `write-` calls.
✅ **Do** use the project's logging framework, one `format` per output,
`princ-to-string` instead of `(format nil "~A" x)`, and `~<NEWLINE>` to
keep format strings under 100 columns.

## Best practices

### Formatting and files

*   Spaces, never tabs; no line over 100 characters. No space after `(` or
    before `)`; no dangling parentheses, except a top-level `eval-when`
    marked with `; eval-when`.
*   One blank line between top-level forms (omit for closely related
    one-line forms). Indent binding data 4 spaces and binding-form bodies 2
    when they start a new line; align call arguments with the first
    argument, or with the function name when it moves to its own line.
*   Start each file with a `;;;` description, then `(in-package #:name)`.
    No authorship or copyright headers. Avoid file-level
    `(declaim (optimize ...))`; prefer narrower scopes.

### Naming

*   Lowercase, hyphenated, spelled out; abbreviate freely only in narrow
    scopes. Never use `/` or `.` in place of `-`.
*   Constants: `+plus-wrapped+`; special (global) variables: `*earmuffs*`;
    predicates: trailing `p`/`-p` only when the value is purely Boolean.
*   No package-name prefixes in symbol names (`varint:length64`, not
    `varint:varint-length64`); idiomatic forms like `foo:make-foo` excepted.
*   Package names: concise, lowercase, hyphenated, singular, no dots, no
    nicknames. File names match package names with a `.lisp` extension
    (`-ci.cc` for C stubs).

### Functions, conditionals, and iteration

*   Docstring every top-level function, macro, type, class, and variable;
    describe the contract (arguments, returns, signaled conditions), not the
    implementation. Use uppercase for symbol names inside docstrings.
*   `when`/`unless` for one alternative, `if` for two, `cond`/`case` for
    more; never a `progn` as an `if` clause. Prefer `and`/`or` when there
    are no side effects.
*   `eql` over `eq` unless performance-critical; `zerop`/`plusp`/`minusp`
    instead of comparing to 0; `:start`/`:end` arguments instead of
    `subseq`.
*   `dolist`/`dotimes` for simple iteration; `with` inside `loop` instead
    of a wrapping `let`; never set iteration variables in the body.
*   Refer to functions as `#'fun`; write `(lambda ...)` without `#'`.
*   Avoid excessive binding-form nesting; split the function or use a
    `nest`-style macro for genuinely deep forms.

### Errors and conditions

*   `assert`, `check-type`, and `etypecase` detect internal bugs only;
    invalid input is handled at runtime with an application-specific error.
*   Call `error` with an explicit condition type, never a bare string;
    document every signaled condition in the function's contract.
*   Never `signal` directly, return a condition as a value, or clean up by
    resignaling; never signal from `unwind-protect` cleanup.
*   Let unknown conditions propagate; if you must handle broadly, handle
    `error`, not `t` or `serious-condition`, and never `ignore-errors`.
*   Prefer `handler-bind` to restarts, and restarts to `throw`/`catch`.
    Prefer logging a warning to `warn`.

### Packages and code structure

*   One package per file; export only the public interface; `::` is for
    tests, the REPL, and temporary hacks only.
*   Design packages to be used via qualifiers (`time:now`); prefer
    `:import-from` over `:use` unless many symbols are needed.
*   Keep assignment style consistent within a package; for new packages,
    group multiple places in one `setf` and prefer `setf` over `setq`.
*   New uses of CLOS are disallowed by this guide; new `print-object`
    methods are allowed. Existing CLOS code follows the local convention.

### Macros and meta-language

*   Never write a macro where a (possibly inlined) function will do,
    including in `macrolet`; prefer `flet`/`labels` there.
*   Keep macros hygienic (`gensym`, `alexandria:with-gensyms`,
    `alexandria:once-only`); evaluate caller forms exactly once; delegate
    logic to a `%name` implementation function (call-with style).
*   Give body macros an empty `()` parameter list so callers can add
    keywords later: `(defmacro with-foo (() &body b) ...)`.
*   Document unhygienic aspects and side effects; macro-defining macros
    need extra care; reader macros require team consensus and must not
    leak outside the system (`named-readtables`, `cl-syntax`).

### Data representation

*   Mostly functional: rebind instead of modifying locals, set slots at
    initialization, and avoid slot setters where possible.
*   `nil` means false or empty list; use an explicit descriptive symbol
    (or multiple values) wherever "missing" could be confused with `nil`.
*   Lists only for homogeneous, sequentially accessed data; prefer proper
    lists with `first`/`rest`/`endp` (improper lists: `car`/`cdr`/`consp`,
    rare).
*   Multiple values only for a small number of results used immediately;
    otherwise return a structure or class.
*   Pairs (cons cells) only for two closely related homogeneous values,
    accessed with `car`/`cdr` and tested with `null`.

## Reference files

*   `lisp-style-guide.md` (repo root) - The full Google-derived Common Lisp
    style guide this skill distills; read the relevant section before
    overriding any rule here.
*   `README.md` (repo root) - Repo-wide review standard: contract, severity,
    finding format.
*   `skills/TEMPLATE.md` - Skeleton this skill follows.
*   `markdown-style-guide.md` - Markdown formatting rules for this repo.