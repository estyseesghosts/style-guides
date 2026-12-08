---
name: bash-style
description: Bash style for writing, reviewing, and refactoring .sh
    shell scripts in this repository. Use for Bash code, shell
    script review or refactor, quoting and word-splitting fixes,
    error handling, and ShellCheck checks.
---

# Bash Style

Write and review Bash scripts for small utilities and simple
wrappers, following `bash-style-guide.md` and the repo-wide
standard in `README.md`.

## When to Use This Skill

*   Writing or editing a Bash executable or library script
    (`.sh` file, or an extensionless executable).
*   Reviewing Bash code for correctness, quoting bugs, word
    splitting, glob expansion, or unchecked failures.
*   Refactoring shell scripts: error handling, `set` options,
    arrays, tests with `[[ … ]]`, or pipeline structure.
*   Checking a script with `bash -n` and ShellCheck before
    shipping it.

## When Not to Use This Skill

*   zsh configuration or startup files, and plain `sh` / Bourne
    shell scripts. Executables here use Bash; do not strive for
    POSIX compatibility or avoid bashisms unless a legacy or
    constrained target forces plain Bourne shell.
*   Scripts that mostly manipulate data, need performance, or
    exceed roughly 100 lines with non-straightforward control
    flow. Rewrite those in a structured language instead.
*   Interactive shell setup (`.bashrc` aliases and similar).
    Aliases are still avoided in scripts; use functions.

## Prerequisites

*   Bash installed. Check with `bash --version`.
*   ShellCheck, recommended for all scripts, large or small.
    Check with `shellcheck --version`; report it as unavailable
    rather than skipping the check silently.

## Workflow

1.  Confirm the file kind: executable scripts start with
    `#!/bin/bash` and minimal flags, and use a `.sh` extension
    or no extension. Libraries use `.sh` and are not executable.
2.  Check scope before writing: shell is for small utilities
    and wrappers that mostly call other utilities. If the work
    is data manipulation, performance-sensitive, or growing
    past 100 lines, switch languages early.
3.  Open the file with a header comment, shell options via
    `set` (so `bash script_name` still works), then constants
    and environment variables at the top.
4.  Group all functions together below the constants. Do not
    hide executable code between functions. For scripts with
    at least one other function, put the program in `main` as
    the bottom-most function and end with `main "$@"`.
5.  Write the body: quote expansions, store argument lists in
    arrays, prefer `[[ … ]]` and `(( … ))`, and use `$( … )`
    command substitution. Declare function variables `local`.
6.  Send errors to stderr, check return values explicitly,
    and give informative exit codes instead of failing silently.
7.  Verify before shipping: `bash -n script.sh`, then
    `shellcheck script.sh` if available, then execute the
    script on the normal path and at least one failure path.

## Examples

Minimal complete script. Save it as `line_count.sh`, make it
executable, and run it with no arguments or with file names.
It creates two temporary demo files when given no arguments:

```bash
#!/bin/bash
#
# Report the line count of each file passed as an argument.
# With no arguments, count lines in two temporary demo files.

set -o errexit
set -o nounset
set -o pipefail

readonly WORK_DIR="$(mktemp -d)"

#######################################
# Remove the temporary working directory.
# Arguments:
#   None
#######################################
cleanup() {
  rm -rf "${WORK_DIR}"
}

#######################################
# Print an error message to stderr.
# Arguments:
#   Message words, joined with spaces.
# Outputs:
#   Writes to stderr.
#######################################
err() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')]: $*" >&2
}

#######################################
# Count the lines in a file.
# Arguments:
#   File to count, a path.
# Outputs:
#   Writes the line count to stdout.
# Returns:
#   Non-zero if the file cannot be read.
#######################################
count_lines() {
  local file_path="$1"
  local line_count=0
  local line
  while read -r line; do
    (( line_count += 1 ))
  done < "${file_path}"
  echo "${line_count}"
}

#######################################
# Print the line count of each file given.
# Arguments:
#   Files to count, paths.
#######################################
report_counts() {
  local count
  local file_count=0
  local file_path
  local total=0
  for file_path in "$@"; do
    if [[ ! -r "${file_path}" ]]; then
      err "Cannot read ${file_path}"
      exit 1
    fi
    count="$(count_lines "${file_path}")"
    (( file_count += 1 ))
    total="$(( total + count ))"
    printf '%s %s\n' "${count}" "${file_path##*/}"
  done
  printf 'Total: %s lines in %s files\n' "${total}" "${file_count}"
}

main() {
  trap cleanup EXIT

  if [[ "${1:-}" == '-h' ]] || [[ "${1:-}" == '--help' ]]; then
    printf 'Usage: %s [file ...]\n' "${0}"
    printf 'With no files, counts lines in two temporary demo files.\n'
    return 0
  fi

  local -a demo_files=()
  local demo_name
  for demo_name in alpha beta; do
    printf 'one\ntwo\nthree\n' > "${WORK_DIR}/${demo_name}.txt"
    demo_files+=("${WORK_DIR}/${demo_name}.txt")
  done

  if (( $# > 0 )); then
    report_counts "$@"
  else
    report_counts "${demo_files[@]}"
  fi
}

main "$@"
```

Run and check it:

```bash
bash -n line_count.sh
chmod +x line_count.sh
./line_count.sh --help
./line_count.sh
./line_count.sh /path/to/a/file.txt
./line_count.sh /path/to/a/missing-file.txt; echo "exit=$?"
shellcheck line_count.sh
```

No-argument output (the demo files each hold three lines):

```text
3 alpha.txt
3 beta.txt
Total: 6 lines in 2 files
```

## Common Pitfalls

❌ **Don't** leave expansions unquoted (`echo $var`, passing
`$*` or `$flags` onward), which splits words, drops empty
strings, and expands globs in the data.
✅ **Do** quote expansions (`"${var}"`, `"${array[@]}"`,
`"$@"`), prefer `"${var}"` over `"$var"`, and keep argument
lists in arrays. Braces alone are not quoting.

❌ **Don't** store a command's argument list in a string and
rely on splitting, nested quotes, or `eval` to recover it.
✅ **Do** build an array (`flags=(--foo --bar='baz')`) and
expand it quoted. Avoid `eval` entirely.

❌ **Don't** declare and assign together when the value comes
from a command substitution: `local x="$(func)"` masks the
failure, because `$?` then reports `local`, not `func`.
✅ **Do** separate the statements: `local x`, then
`x="$(func)"`, then check `$?`.

❌ **Don't** pipe into `while` when the loop body must update
variables for later code; the pipe runs the loop in a subshell
and the updates are lost.
✅ **Do** use process substitution (`done < <(command)`) or
`readarray`, and never iterate with `for x in $(…)`, which
splits on whitespace instead of lines.

❌ **Don't** use backticks, `[ … ]`, `test`, filler tests like
`"${var}X" == "valX"`, or `[[ … > … ]]` for numbers (that is a
lexicographic comparison).
✅ **Do** use `$( … )`, `[[ "${var}" == "val" ]]`, explicit
`-z` / `-n`, and `(( … ))` for numeric comparison. Quote the
right side of `==` / `=~` only when a literal string or the
pattern semantics require it.

❌ **Don't** ignore failures: assume a pipeline succeeded, or
read `PIPESTATUS` several commands later, after it is wiped.
✅ **Do** check critical commands directly
(`if ! mv …; then err …; exit 1; fi`), set `set -o pipefail`,
and copy `"${PIPESTATUS[@]}"` into an array immediately when
the failing stage matters.

❌ **Don't** write a bare `(( i++ ))` as a statement under
`set -e`; when the old value is zero the expression returns
non-zero and the script exits.
✅ **Do** use `(( i += 1 ))`, an assignment, or an `if (( … ))`
test for increments and decrements.

❌ **Don't** expand a bare `*` for filenames; a file named
`-f` becomes an option to the command.
✅ **Do** use an explicit path such as `./*`, and prefer
builtins (parameter expansion, `[[ =~ ]]`, `$(( … ))`) over
external `expr`, `sed`, or `echo` pipelines for simple work.

## Best Practices

*   Start executables with `#!/bin/bash` and minimal flags;
    set options with `set` (`errexit`, `nounset`, `pipefail`)
    so `bash script_name` behaves the same.
*   Never make shell scripts SUID/SGID; use `sudo` for elevated
    access instead.
*   Indent 2 spaces, no tabs (the `<<-` here-document body is
    the only exception). Keep lines to 80 characters; split
    long strings with here-docs or embedded newlines.
*   Keep `; then` and `; do` on the `if` / `for` / `while` line;
    put `else`, `fi`, and `done` on their own aligned lines.
*   Split long pipelines one segment per line, pipe at the
    start of the continuation line, with `\` continuations.
*   Indent `case` alternatives 2 spaces; avoid `;&` and `;;&`.
*   Name functions and variables lowercase with underscores;
    use `name()` with braces on the same line, consistently.
*   Capitalize constants and exported variables, declare them
    at the top, and mark constants `readonly` immediately.
*   Use `local` for function variables and loop variables.
*   Give every file a header comment, and give non-obvious
    functions (and all library functions) a header listing
    Globals, Arguments, Outputs, and Returns. Use
    `# TODO(name): …` for temporary work.
*   Route diagnostics to stderr (an `err` helper is fine) and
    keep stdout for real output.
*   Use `$( … )`, functions instead of aliases, and
    `(( … ))` / `$(( … ))` arithmetic — never `let`, `$[ … ]`,
    or `expr`. Inside `(( … ))`, omit `$` before variable names.
*   Prefer a builtin over a separate process when both work.
*   Stay consistent with the surrounding file when editing
    existing code, even where a newer style exists.

## Reference Files

*   `bash-style-guide.md` — the full Bash style source for
    this skill; consult it for edge cases not covered here.
*   `README.md` — the repo-wide code review standard that
    applies to Bash as to every other language.
