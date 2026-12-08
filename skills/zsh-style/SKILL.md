---
name: zsh-style
description: Write and review native Zsh code (.zsh scripts, functions, .zshrc, completion) following the repo zsh style guide. Use for Zsh authoring, review, refactor, or Bash-to-Zsh migration where zsh features are intentional and shell scripts are involved.
license: Complete terms in LICENSE.txt
---

# Zsh Style

Write native zsh, not Bash run under zsh, and review it under
`README.md`. Distill `zsh-style-guide.md`; do not copy it wholesale.

## When to use this skill

*   Writing or reviewing Zsh: `.zsh` scripts, shell functions,
    `.zshrc`/`.zshenv`/`.zprofile`, completion, prompts, or ZLE.
*   Migrating a Bash script to zsh where zsh features are the point.

## When not to use this skill

*   POSIX `sh` for minimal install/boot/recovery scripts that must run
    without zsh.
*   Bash scripts using `mapfile`, `BASH_SOURCE`, `declare -A`,
    Bash completion, or Readline — use the Bash guide instead.
*   Parsing structured data or complex state — use Python or another
    language, not shell expansion tricks.

## Prerequisites

*   zsh 5.8–5.9.2; test the installed version (`zsh --version`).
    macOS ships `/bin/zsh`; Linux may not have zsh at all.
*   Native zsh only: `zsh -n` parses; it does not test expansion,
    options, or external utilities. ShellCheck does not check native
    zsh — never relabel a zsh script as Bash to satisfy it.

## Workflow

1.  Establish the contract first: supported zsh versions, macOS vs
    Linux, interactive vs login vs `cron`/`systemd`/`launchd`, inputs
    that may contain spaces/newlines, and whether data may be deleted.
2.  Pick the file kind and shebang: executable script
    (`#!/usr/bin/env zsh`, or `#!/bin/zsh` for a managed Mac),
    sourced library (no `main` on import), or interactive startup.
    Changing a shebang does not migrate the language.
3.  Set the baseline: `emulate -R zsh` at script top,
    `emulate -L zsh` inside functions, then only the options needed
    (for example `setopt pipe_fail`). Do not paste a Bash
    `set -e`/`set -u`/`pipefail` snippet and assume zsh semantics.
4.  Separate definitions from entry point: constants and helpers
    before callers, one `main` called exactly once at the end.
5.  Check every meaningful command's status explicitly
    (`if ...; then`, `|| return`, `|| exit`); do not rely on
    `ERR_EXIT` alone. Capture `pipestatus` on the very next line
    after a pipeline, before any other command, if stage statuses
    matter.
6.  Verify, then report honestly: run `zsh -n`, execute functional
    tests under the target zsh/OS, and state version, OS, commands
    run, and anything unverified. Per `README.md`, never claim a
    test, a platform, or a measurement you did not actually do.

## Examples

A complete script in guide style — counts regular `.log` files
directly inside one directory, no writes, machine-readable stdout:

```zsh
#!/usr/bin/env zsh
# Count regular .log files directly inside a directory.
#
# Usage: count-logs.zsh DIRECTORY
# Output: one decimal count on stdout
# Exit: 0 success, 2 invalid arguments/input directory
# Requires: zsh 5.8+; macOS or Linux.
# Side effects: none.

emulate -R zsh
setopt pipe_fail

show_usage() {
  print -ru2 -- 'usage: count-logs.zsh DIRECTORY'
}

count_logs() {
  emulate -L zsh

  local directory="$1"
  local -a log_files
  # (.) matches regular files; (N) permits an empty directory.
  log_files=("$directory"/*.log(.N))
  print -r -- "${#log_files[@]}"
}

main() {
  emulate -L zsh

  if (( $# != 1 )); then
    show_usage
    return 2
  fi

  if [[ $1 == --help || $1 == -h ]]; then
    show_usage
    return 0
  fi

  local directory="$1"
  if [[ ! -d $directory || ! -r $directory ]]; then
    print -ru2 -- "error: not a readable directory: $directory"
    return 2
  fi

  count_logs "$directory"
}

main "$@"
```

Verify it (declare the language of every block you add):

```sh
zsh -n ./count-logs.zsh
zsh -f ./count-logs.zsh --help
zsh -f ./count-logs.zsh "/tmp/a directory"
```

## Common pitfalls

❌ **Don't** index arrays from 0 or use Bash slicing/`mapfile`;
native zsh arrays start at 1 and `$array` expands its elements.
✅ **Do** forward arguments with `"${array[@]}"` and read the first
element as `${array[1]}`.

❌ **Don't** enable `SH_WORD_SPLIT` or `KSH_ARRAYS` globally to fake
Bash behavior, and don't split with `${=value}` casually.
✅ **Do** use explicit arrays and documented expansion flags such as
`${filename:t}` (basename) or `${(@s/:/)text}` for one split.

❌ **Don't** quote a whole glob (`"$dir/*.log"`) or ignore unmatched
patterns; `NOMATCH` errors by default, unlike Bash.
✅ **Do** quote only the prefix and scope the exception locally:
`("$dir"/*.log(N))` permits zero matches at that one glob.

❌ **Don't** name a saved status `status` — it is read-only in zsh,
so even `local status=$?` fails at runtime.
✅ **Do** save it as `rc` or `exit_code`, and capture it in an `else`
branch, since `$?` after `if ! cmd` is the negated status.

❌ **Don't** use `(( count++ ))` as a status-sensitive command; it
fails when the old value is 0.
✅ **Do** mutate with `count=$(( count + 1 ))`.

❌ **Don't** build command strings or split them back apart, and
never `eval` untrusted text.
✅ **Do** build an argument array and pass `"${args[@]}"`.

❌ **Don't** write diagnostics to stdout, loop over `$(find ...)`
output, or let `rm -rf` target an unvalidated variable.
✅ **Do** send diagnostics to stderr (`print -ru2 -- ...`), use
globs/`find -exec` for arbitrary filenames, and validate the target
before any destructive operation.

❌ **Don't** put frameworks, `compinit`, or output in `.zshenv`, or
interactive settings in noninteractive scripts.
✅ **Do** keep `.zshenv` tiny and silent, put completion/prompts/ZLE
in `.zshrc`, and treat `path`/`PATH` tied-array entries as trusted.

## Best practices

*   Indent with two spaces, never tabs; aim for 80 columns; one
    statement per line; no spaces around `=` in assignments.
*   Quote expansions that mean one argument even though native zsh
    does not split scalars; single-quote literals, double-quote
    interpolation.
*   Use `$(...)`, not backticks; use `[[ ... ]]` for file/string/
    pattern tests and `(( ... ))` for arithmetic — don't mix `-eq`
    operators into `(( ... ))`.
*   Distinguish unset from empty: `${var-default}` vs
    `${var:-default}`, and `${+var}` to test existence.
*   Use functions, not aliases, for logic or arguments; keep aliases
    to short interactive conveniences and never in scripts.
*   Declare `local` variables in functions with types where they
    prevent real errors (`local -a`, `local -A`, `local -i`); never
    shadow `path`, `status`, `pipestatus`, `fpath`, or `RANDOM`.
*   Name functions as lowercase verb phrases (`validate_input`),
    variables `lower_snake_case`, exports uppercase; reserve
    leading-underscore names for completion functions (`_mytool`).
*   Check dependencies with `command -v` and version separately;
    pass `--` to external commands where supported; never depend on
    a setuid shell script for privilege.
*   Clean up temporaries in a `trap` owned by the creating function
    or subshell; never `mktemp` substitutes or unguarded `rm -rf`.
*   Prefer builtins/expansion for simple string/path work; measure
    before claiming a per-item subprocess loop is too slow.

## Reference files

*   `zsh-style-guide.md` — authoritative native-zsh rules, Bash
    migration checklist, interactive-config and portability detail.
*   `README.md` — repo-wide review standard: contract first, verify
    with real tests, rank findings by impact, report uncertainty.
*   `skills/TEMPLATE.md` — skeleton and field notes this skill
    follows.
