# Zsh Style Guide

A practical style guide for writing and maintaining Z shell scripts, functions, and interactive configuration on macOS and Linux.

This guide follows the organization and prescriptive style of the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html), adapted to **native zsh**, not Bash syntax run under zsh. It complements this repository's [Code Quality and Maintenance Review Standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md) and [Bash guide](https://github.com/estyseesghosts/style-guides/blob/master/bash-style-guide.md). It is not an official Google or zsh-project style guide.

**Target:** zsh 5.8–5.9.2, with 5.9.2 the current upstream release as of November 2026. Test the **installed** version: Apple's system zsh and Linux distributions may ship different versions. The [official manual](https://zsh.sourceforge.io/Doc/Release/) describes zsh 5.9.2; the [release notes](https://zsh.sourceforge.io/releases.html) document changes. This guide avoids newer-version-only syntax unless identified.

## Table of Contents

| Section | Contents |
| --- | --- |
| [Background](#background) | [Which Shell to Use](#which-shell-to-use) · [When to Use Zsh](#when-to-use-zsh) · [How Zsh Differs from Bash](#how-zsh-differs-from-bash) |
| [Shell Files and Interpreter Invocation](#shell-files-and-interpreter-invocation) | [File Extensions and Shebangs](#file-extensions-and-shebangs) · [Invoking Scripts](#invoking-scripts) · [SUID/SGID and Privilege](#suidsgid-and-privilege) |
| [Environment](#environment) | [Startup and Environment](#startup-and-environment) · [STDOUT vs STDERR](#stdout-vs-stderr) · [Locale and External Tools](#locale-and-external-tools) |
| [Comments](#comments) | [File Header](#file-header) · [Function Comments](#function-comments) · [Implementation Comments](#implementation-comments) · [TODO Comments](#todo-comments) |
| [Formatting](#formatting) | [Indentation](#indentation) · [Line Length and Long Strings](#line-length-and-long-strings) · [Pipelines](#pipelines) · [Control Flow](#control-flow) · [Quoting](#quoting) · [Whitespace and Grouping](#whitespace-and-grouping) |
| [Features and Bugs](#features-and-bugs) | [Syntax and Linting](#syntax-and-linting) · [Options and Emulation](#options-and-emulation) · [Errors and Status](#errors-and-status) · [Command Substitution](#command-substitution) · [Test, `[[ ... ]]`, and Arithmetic](#test----and-arithmetic) · [Testing Strings and Unset Parameters](#testing-strings-and-unset-parameters) · [Parameters and Expansion](#parameters-and-expansion) · [Globbing](#globbing) · [Extended Globs and Pattern Matching](#extended-globs-and-pattern-matching) · [Arrays](#arrays) · [Associative Arrays](#associative-arrays) · [Arithmetic](#arithmetic) · [Reading Input](#reading-input) · [Redirection and Process Substitution](#redirection-and-process-substitution) · [Traps and Cleanup](#traps-and-cleanup) · [Sourcing, Autoloading, and Modules](#sourcing-autoloading-and-modules) · [`eval` and Code Construction](#eval-and-code-construction) |
| [Aliases](#aliases) | [Aliases vs Functions](#aliases-vs-functions) |
| [Naming Conventions](#naming-conventions) | [Function Names](#function-names) · [Variable Names](#variable-names) · [Constants and Environment Variables](#constants-and-environment-variables) · [Source Filenames](#source-filenames) · [Local Variables](#local-variables) · [Function Location](#function-location) · [Main](#main) |
| [Calling Commands](#calling-commands) | [Checking Return Values](#checking-return-values) · [Builtins vs External Commands](#builtins-vs-external-commands) · [Option-Safe Arguments](#option-safe-arguments) · [Command Detection and Version Checks](#command-detection-and-version-checks) · [Working Directories and Paths](#working-directories-and-paths) |
| [Interactive Configuration](#interactive-configuration) | [Startup Files](#startup-files) · [`PATH` and the `path` Array](#path-and-the-path-array) · [A Minimal `.zshrc`](#a-minimal-zshrc) · [Completion](#completion) · [History](#history) · [Prompts](#prompts) · [ZLE](#zle) · [Plugins, Themes, and Startup Cost](#plugins-themes-and-startup-cost) |
| [macOS and Linux](#macos-and-linux) | [macOS](#macos) · [Linux](#linux) · [Portability Between Platforms](#portability-between-platforms) · [Bash Migration Checklist](#bash-migration-checklist) |
| [Security, Testing, and Performance](#security-testing-and-performance) | [Security](#security) · [Testing](#testing) · [Performance](#performance) |
| [Reference Script](#reference-script) | [A Complete Script](#a-complete-script) · [Regression Cases](#regression-cases) |
| [Review Checklist](#review-checklist) | [Before Shipping](#before-shipping) |
| [Primary References](#primary-references) | Upstream manuals, platform guidance, and related project standards |
| [When in Doubt: Be Consistent](#when-in-doubt-be-consistent) | Local conventions and exceptions |

## Background

Unless indicated otherwise, code fragments using `local` are shown inside a function body. Complete executable examples appear near the end of the guide.

### Which Shell to Use

**Use `zsh` for scripts that intentionally depend on zsh features. Use `/bin/sh` for genuine POSIX portability, and Bash when the script is Bash.** Changing a shebang does not migrate the language.

- Use `zsh` for interactive setup, shell functions, completion, arrays/maps, glob qualifiers, parameter expansion, and macOS automation when zsh is a documented dependency.
- Use POSIX `sh` for small installation or boot scripts that must run in minimal environments, containers, recovery tools, or systems without zsh.
- Use Bash when a project already has Bash-specific scripts, `mapfile`, `BASH_SOURCE`, Bash `readarray`, Bash associative-array conventions, or Bash toolchain assumptions.
- Use Python, Swift, or another language when parsing structured data, implementing complex state, or coordinating substantial error recovery dominates the task.

Zsh is a powerful scripting language and an interactive shell; it is **not** a POSIX shell in its default mode. Its `sh`/`ksh` emulation is not a promise of full Bash compatibility. Sources: [zsh introduction](https://zsh.sourceforge.io/Doc/Release/Introduction.html), [zsh roadmap](https://zsh.sourceforge.io/Doc/Release/Roadmap.html), [Scripting OS X: scripting zsh](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

### When to Use Zsh

Shell is best at orchestrating commands, manipulating paths, configuring environments, and gluing existing utilities together. Favor a script when the task is mostly subprocesses and filesystem work. Favor a different language when correctness depends on complex records, binary formats, large data sets, concurrency, or nontrivial protocols.

**Before writing:** determine supported zsh versions; macOS/Linux distribution and architecture; whether execution is interactive, login, noninteractive, CI, `launchd`, `cron`, or `systemd`; which external utilities are required; whether files can contain spaces/newlines; and whether the script may delete or overwrite data. This follows the repository [review standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md).

### How Zsh Differs from Bash

Differences are semantic, not merely cosmetic:

| Topic | Native zsh | Typical Bash |
| --- | --- | --- |
| Scalar substitution | Unquoted `$value` normally stays **one word**; `SH_WORD_SPLIT` changes this | Unquoted `$value` undergoes word splitting and filename expansion |
| Arrays | Indexed from **1** by default | Indexed from **0** |
| Array expansion | `$array` expands the elements; use `"${array[@]}"` for explicit argument preservation | Use `"${array[@]}"` to preserve elements |
| Associative maps | `typeset -A map`; key/value expansion via zsh flags | `declare -A map` (Bash 4+) |
| Nonmatching glob | By default, `NOMATCH` reports an error | By default, literal pattern remains |
| Globs | `**/`, qualifiers `(.N)`, `(/N)`, extended patterns | Different `globstar`, `extglob`, `nullglob` mechanisms |
| Parameter expansion | Extensive zsh flags `${(f)...}`, `${(q)...}`, `${(k)...}` | Different parameter operators and expansions |
| Path | Tied scalar `$PATH` and array `$path` | `$PATH` is a scalar |
| Completion | `compinit`, `compdef`, styles, `fpath` | `complete`, `compgen`, Readline and bash-completion |
| Editor | Zsh Line Editor (`zle`) | GNU Readline |
| Function isolation | `emulate -L zsh` for local option context | No direct equivalent |
| Portability | Needs a zsh interpreter | Needs compatible Bash interpreter |

**Do not:** assume `[[ ... ]]`, `echo`, `read`, `set -e`, `for`, `source`, globbing, or array subscripts have perfectly identical semantics across shells. Consult the [zsh expansion chapter](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [options](https://zsh.sourceforge.io/Doc/Release/Options.html), [parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html), and [Scripting OS X migration notes](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

## Shell Files and Interpreter Invocation

### File Extensions and Shebangs

Executable zsh scripts should start with a shebang naming zsh. The extension is informational; it does not select the interpreter.

```zsh
#!/usr/bin/env zsh

emulate -R zsh
```

`#!/usr/bin/env zsh` uses the zsh found on `PATH` (appropriate for a zsh installed through a distribution package manager or Homebrew). `#!/bin/zsh` uses the system path on macOS. Use an absolute, validated interpreter path when the execution environment requires a specific version or must not trust `PATH`.

- Prefer `.zsh` for zsh-specific scripts committed alongside Bash or POSIX scripts; a simple executable in `bin/` may have no extension.
- Prefer a plain `#!/bin/zsh` on managed Macs if reliance on the system zsh is intentional.
- Use `#!/usr/bin/env zsh` only when `env` and a trustworthy `PATH` are available.
- Do not use a `#!/bin/bash` shebang for zsh syntax or vice versa.
- Do not assume `/usr/local/bin/zsh` works on Apple Silicon: Homebrew commonly lives under `/opt/homebrew`, but installations can differ.
- Do not rely on shebang parsing to handle arbitrary multiple flags; set shell options on separate lines.

The script's interpreter is determined by the shebang, not by the login shell selected in Terminal. Sources: [Scripting OS X: shebang](https://scriptingosx.com/2017/10/on-the-shebang/), [Scripting OS X: migrating scripts](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/), [zsh invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html).

### Invoking Scripts

```sh
zsh --version
zsh -n ./scripts/release.zsh      # Parse only; does not run commands
zsh ./scripts/release.zsh --help  # Explicit interpreter
chmod +x ./scripts/release.zsh
./scripts/release.zsh --help      # Shebang used by the OS
```

A zsh source file can be executed as a new process, or **sourced** into the caller's process:

```zsh
zsh ./tool.zsh                    # New shell; isolation
source ./library.zsh             # Current shell; shared state
```

Sourcing is appropriate for small libraries or deliberate configuration; it also imports variable assignments, option changes, functions, aliases, traps, and potentially `cd` changes. Do not source a full executable's `main` body. Separate reusable definitions from entry-point execution. If user startup state must not affect the script, inspect `zsh -f` and `emulate -R zsh`; note that `-f` does not necessarily eliminate all system-level startup processing. Sources: [invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html), [startup files](https://zsh.sourceforge.io/Doc/Release/Files.html), [builtins: source/emulate](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html).

### SUID/SGID and Privilege

**Never depend on a setuid or setgid shell script for privilege elevation.** Shell scripts inherit complex interpreter and environment behavior, and many systems ignore setuid bits on scripts. Use a constrained privileged helper or controlled `sudo`/service mechanism with explicit authorization.

- Request elevated privileges only for operations requiring them.
- Validate target paths and permissions before destructive privileged operations.
- Never run arbitrary plugin, completion, or user-controlled source code with elevated privileges.
- Do not prescribe `sudo chmod -R` or `sudo chown -R` to fix an unexplained configuration error.

See the [Google Shell Style Guide: SUID/SGID](https://google.github.io/styleguide/shellguide.html#suid-sgid) and [zsh invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html).

## Environment

### Startup and Environment

A script must not rely on the author's prompt, aliases, functions, completion system, interactive options, or local aliases. Establish needed configuration explicitly.

```zsh
#!/usr/bin/env zsh
emulate -R zsh
setopt pipe_fail

# Resolve external commands through an explicit environment policy.
command -v git >/dev/null 2>&1 || {
  print -ru2 -- 'error: git is required'
  exit 127
}
```

`emulate -R zsh` resets settable options to a native zsh baseline, subject to documented exceptions. It is not a sandbox, environment scrubber, or substitute for validating inputs. `emulate -L zsh` inside a **function** makes option, trap, and pattern effects local. See [emulate builtin](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html) and [Scripting OS X: zsh scripting](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

Define a clear environment policy:

- Use `${HOME}`, `$TMPDIR`, `$XDG_CONFIG_HOME`, and other environment variables only after considering whether they are set, writable, and trustworthy.
- Do not overwrite the user's entire `PATH` just to ensure a familiar command runs. Add known directories only if required, or use explicit absolute paths.
- Do not `cd` implicitly in a sourced library. A command wrapper should restore the caller's working directory, or use a subshell.
- Use `command -v`/`whence` to check dependencies; resolve versions separately where syntax differs.
- Avoid environment-specific defaults embedded in reusable library functions.

### STDOUT vs STDERR

**STDOUT is program output. STDERR is diagnostics.** Write progress, warnings, and failures to stderr; reserve stdout for values that callers may pipe or capture.

```zsh
# Machine-readable result:
print -r -- "$output_path"

# Diagnostic:
print -ru2 -- "error: cannot read $input_path"
```

`print` is a zsh builtin; `-r` prevents backslash interpretation, `-u2` selects file descriptor 2, and `--` ends option parsing. `printf '%s\n' ...` is also a reliable choice. Prefer `printf` when another shell may execute snippets. Avoid `echo -e`, `echo -n`, and `echo` for arbitrary data because option/escape interpretation varies across shells and settings. Sources: [zsh builtin commands](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [Google shell environment guideline](https://google.github.io/styleguide/shellguide.html#environment).

```zsh
printf '%s\n' "$value"         # Portable diagnostic/output pattern
print -r -- "$value"           # Native zsh equivalent
print -ru2 -- 'warning: retrying'
```

### Locale and External Tools

Character classes, sorting, case conversion, decimal formatting, and external utilities may depend on locale. Use an explicit locale only where semantics require one; do not globally force `LC_ALL=C` for text that must support international characters.

```zsh
# For an explicitly byte-oriented external tool, scope the environment:
LC_ALL=C grep -F -- "$needle" "$file"
```

For actual Unicode user input, test under UTF-8 locales. On macOS, `/usr/bin` utilities often implement BSD interfaces; on Linux, many systems use GNU versions. **Do not assume `sed -i`, `date -d`, `readlink -f`, `stat -c`, or `find` flags are portable.** Check the target utilities, not just the shell. Sources: [Scripting OS X: shell and macOS](https://scriptingosx.com/macos-terminal-and-shell/), [GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/), [macOS man pages](https://www.manpagez.com/).

## Comments

### File Header

Every nontrivial executable must say what it does, what it requires, how it is invoked, and whether it changes user data. Place the shebang first.

```zsh
#!/usr/bin/env zsh
# Collect log files from a directory into a timestamped archive.
#
# Usage: archive-logs.zsh SOURCE_DIR OUTPUT_FILE
# Requires: zsh 5.8+, tar; macOS or Linux.
# Side effects: creates OUTPUT_FILE; never deletes source files.
```

Do not add a redundant comment such as `# This script is written in zsh`. The shebang already conveys that. Follow [Google's file-header guidance](https://google.github.io/styleguide/shellguide.html#file-header) and the repository's [documentation standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md).

### Function Comments

Comment public or non-obvious functions with a short contract: inputs, output/status, side effects, and assumptions. Simple private helpers with descriptive names need not be narrated.

```zsh
# Check whether a file is inside an approved directory.
# Arguments:
#   $1: absolute candidate path
#   $2: absolute allowed directory
# Output: none
# Returns: 0 when approved, nonzero otherwise
# Does not resolve symlinks; caller must handle that separately.
within_directory() {
  emulate -L zsh
  # Implementation omitted.
}
```

A comment must describe the **real** guarantee. Do not claim a path check protects against symlink races unless it actually does. Document surprising limitations and failure modes. See [Google function comments](https://google.github.io/styleguide/shellguide.html#function-comments).

### Implementation Comments

Explain *why* a less-obvious operation is required, rather than restating the command:

```zsh
# The vendor command returns failure for an empty but valid result.
# Treat only that documented status as empty; preserve other errors.
```

Use comments for shell-specific details that are easy to break during refactoring, such as option scope, NUL-delimited parsing, glob qualifier semantics, and POSIX-tool portability. Avoid block-art banners and per-line narration. Source: [Google implementation comments](https://google.github.io/styleguide/shellguide.html#implementation-comments).

### TODO Comments

```zsh
# TODO(issue-214): Add a BSD-compatible fallback for this GNU-only flag.
```

Use a responsible owner or issue and a concrete unresolved condition; remove stale TODOs. Do not use TODOs to defer correctness or security work needed for the current change. Source: [Google TODO comments](https://google.github.io/styleguide/shellguide.html#todo-comments).

## Formatting

### Indentation

**Use two spaces per indentation level. Never use tabs for indentation.** Keep command and control-flow layout uniform.

```zsh
if [[ -r $config_file ]]; then
  for item in "${items[@]}"; do
    process_item "$item" || return
  done
else
  print -ru2 -- "error: cannot read $config_file"
  return 1
fi
```

### Line Length and Long Strings

Aim for 80 columns for comments and most code. A longer line is acceptable when breaking it would obscure a URL, regex, command, or path; do not add fragile backslash continuations merely to satisfy a limit.

```zsh
rsync \
  --archive \
  --delete \
  --itemize-changes \
  -- "$source_dir/" "$target_dir/"
```

When `--delete` is used, explicitly document whether destination-only files are expected to be removed. Long pipelines should place `|` at the end of the preceding line or use consistent alignment; prefer short steps for diagnostics. Source: [Google formatting](https://google.github.io/styleguide/shellguide.html#formatting).

### Pipelines

Put a short pipeline on one line; wrap longer pipelines consistently:

```zsh
find "$root" -type f -name '*.log' -print |
  sort |
  head -n 20
```

This is only a display example: `head` may close its input early, so upstream `find`/`sort` can fail with SIGPIPE. **Do not add `setopt pipe_fail` and assume every truncated pipeline should succeed.** If early termination is intentional, handle its exit behavior explicitly.

Prefer intermediate variables/files where you must inspect status or preserve output. Never use a text pipeline to enumerate filenames if names may contain newlines. Sources: [zsh pipelines](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html), [options: PIPE_FAIL](https://zsh.sourceforge.io/Doc/Release/Options.html).

### Control Flow

Use `if`, `elif`, `else`, `fi`, and `case ... esac`; keep tests and actions distinct. Use explicit braces around functions, not compressed one-liners.

```zsh
case $mode in
  (backup)
    create_backup "$source" "$target" || return
    ;;
  (verify)
    verify_backup "$target" || return
    ;;
  (*)
    print -ru2 -- "error: unsupported mode: $mode"
    return 2
    ;;
esac
```

zsh supports optional alternate control forms (including shorthand `if`/`for` syntax). Prefer conventional multiline forms in shared scripts; compact syntax is better reserved for interactive use. Source: [zsh grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html).

Use arithmetic conditions for arithmetic; `[[ ... ]]` for file, string, and pattern checks:

```zsh
if (( attempts >= max_attempts )); then
  return 1
fi

if [[ -f $file && -r $file ]]; then
  process_file "$file"
fi
```

### Quoting

**Quote variable expansions when they represent a single argument, even though native zsh does not normally split scalars.** This keeps the intention visible and protects code from later option changes, shell migration, and special expansion flags.

```zsh
# Preferred:
copy_file "$source_file" "$target_file"

# Prefer explicit array forwarding:
run_command "${arguments[@]}"

# Literal string: single quotes.
pattern='*.log'

# Interpolated string: double quotes.
message="saved to $target_file"
```

Do not cargo-cult Bash's split/glob assumptions. In native zsh, unquoted scalar expansion usually remains one word and does not automatically glob. Quote intentionally anyway; use `"${array[@]}"` for forwarding arrays. **Do not use `${=value}` unless splitting is specifically required and documented.** Sources: [zsh expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Scripting OS X: word splitting](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

When embedding patterns in `[[ ... ]]`, know that quoting the pattern operand changes whether its metacharacters are treated as patterns. Avoid pattern substitutions that silently change meaning when quoted. For literal equality, quote the right-hand string; for deliberate glob matching, use a literal pattern:

```zsh
[[ $filename == *.log ]]           # Pattern match
[[ $filename == "$expected" ]]    # Literal string equality
```

### Whitespace and Grouping

- One statement per line in nontrivial code.
- A blank line between logically distinct phases; two between top-level functions only if helpful.
- Put spaces around comparisons and assignment-adjacent arithmetic, but **not** in shell assignments (`name=value`).
- Do not put spaces around the `=` of an assignment; `name = value` executes a command.
- Use `"$(...)"` to make command substitution boundaries clear, but verify the command's exit status separately.
- Prefer `${name}` when concatenating text to a variable name, e.g. `"${prefix}_archive"`.

See [zsh grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html) and [Google shell formatting](https://google.github.io/styleguide/shellguide.html#formatting).

## Features and Bugs

### Syntax and Linting

**Run the actual zsh parser.** ShellCheck is valuable for Bourne-family scripts, but its Bash/sh rules do not constitute a native-zsh semantic checker and it does not provide full zsh support. Do not label a zsh script as Bash only to make ShellCheck accept it.

```sh
zsh -n ./scripts/tool.zsh
zsh -f -n ./scripts/tool.zsh
```

`-n` checks parsing; it does **not** test expansion, option behavior, external utilities, cleanup, or results. `-f` reduces user configuration effects, subject to zsh's startup rules. Execute functional tests under target zsh versions and operating systems. For POSIX `sh` and Bash files, run ShellCheck with the **actual** target dialect. Sources: [zsh invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html), [ShellCheck: unsupported zsh dialect](https://www.shellcheck.net/wiki/SC1071), [zsh grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html).

Use `zsh -x` for tracing *only with redacted test data*; it can expose secrets, file names, and arguments. Do not commit traces containing credentials.

### Options and Emulation

Zsh has many options whose effects extend beyond a single command. The same script can behave differently when sourced from an interactive shell that has customized its options. Establish a known baseline:

```zsh
#!/usr/bin/env zsh
emulate -R zsh
setopt pipe_fail
```

For functions, use local emulation:

```zsh
process_items() {
  emulate -L zsh
  setopt local_options pipe_fail

  local item
  for item in "$@"; do
    print -r -- "$item"
  done
}
```

`emulate -L zsh` enables local handling for options, traps, and patterns and is normally sufficient without repeating `local_options`. It does **not** make changes to global variables, files, the working directory, or positional data disappear. Prefer setting options in a function rather than mutating an entire sourced shell. See [zsh emulate](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [functions](https://zsh.sourceforge.io/Doc/Release/Functions.html).

Useful options and cautions:

Zsh option names are **case-insensitive and ignore underscores**: `setopt pipe_fail`, `setopt PIPE_FAIL`, and `setopt pipefail` are equivalent. Use lowercase-with-underscores in executable snippets and the manual's uppercase names in reference tables. Source: [zsh options: specifying options](https://zsh.sourceforge.io/Doc/Release/Options.html).

| Option | Effect | Guidance |
| --- | --- | --- |
| `PIPE_FAIL` | Pipeline fails if an element fails; returns rightmost nonzero status | Recommended for scripts that require all stages to succeed; handle intentional SIGPIPE |
| `ERR_EXIT` | Exit after many unchecked failures | Not a complete exception system; has conditional/context exceptions |
| `ERR_RETURN` | Return from function after many unchecked failures | Can be useful in functions; test conditional contexts |
| `NO_UNSET` | Error when expanding unset parameters | Optional; can complicate legitimate optional environment variables |
| `NOMATCH` | Unmatched filename patterns are errors | Usually safer than silently passing a pattern |
| `NULL_GLOB` | Unmatched filename patterns disappear | Scope to intended glob logic; prefer `(N)` locally |
| `SH_WORD_SPLIT` | Splits unquoted scalar expansions | Do **not** enable globally for new native-zsh code |
| `KSH_ARRAYS` | Alters array index and expansion rules | Do **not** use casually; it invalidates examples and assumptions |
| `EXTENDED_GLOB` | Adds advanced pattern syntax | Scope when necessary and document patterns |
| `MULTIOS` | Multiple redirections may behave as implicit tees/cats | Do not assume Bash redirection behavior |
| `INTERACTIVE_COMMENTS` | Allows `#` comments during interactive input | Useful in `.zshrc`; irrelevant to ordinary script style |

Avoid unreviewed universal 'strict mode' snippets. In particular, `set -e`, `set -u`, `set -o pipefail` is a Bash-oriented idiom whose exact failure and expansion semantics differ in zsh. Source: [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html), [Scripting OS X: shell options](https://scriptingosx.com/2019/06/moving-to-zsh-part-3-shell-options/).

For a **one-command** behavior change, prefer a local qualifier or subshell rather than changing global options:

```zsh
# Missing matches should produce an empty array just here.
local -a logs
logs=("$log_dir"/*.log(N))
```

Do not set `NULL_GLOB` globally merely to quiet an expected missing directory, and do not set `NO_NOMATCH` globally to avoid investigating a broken pattern.

### Errors and Status

Every external command and meaningful pipeline has an exit status: 0 usually means success; nonzero means a failure or another command-specific condition. Read the contract of each tool. A command that produces zero lines may still succeed; a command returning `1` may mean 'no match' rather than a fatal error.

```zsh
if ! mkdir -p -- "$output_dir"; then
  print -ru2 -- "error: cannot create $output_dir"
  return 1
fi
```

**Caution:** `! command` negates the status. `$?` inside that branch is the negated condition's status, not the original command's failure code. Capture original statuses with an `else` branch when needed:

```zsh
if git -C "$repo" fetch --quiet; then
  :
else
  # `status` is a read-only zsh parameter; use an ordinary variable.
  local rc=$?
  print -ru2 -- "error: git fetch failed ($rc)"
  return "$rc"
fi
```

Avoid `command || true` for significant work; it masks failures. Avoid blindly trusting `ERR_EXIT` (`set -e`) to catch every failure: boolean lists, conditions, function call contexts, pipelines, and subshells have rules that must be tested. Explicit `if ...; then`, `|| return`, and `|| exit` are clearer at required boundaries. Sources: [zsh grammar: command execution](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html), [zsh options: `ERR_EXIT`, `ERR_RETURN`, `PIPE_FAIL`](https://zsh.sourceforge.io/Doc/Release/Options.html).

A pipeline's default status is that of its rightmost command. If every stage matters, enable `PIPE_FAIL`; if you need to diagnose individual stages, inspect the zsh `pipestatus` array **immediately after** the pipeline, before running any other command. Preserve the status list without clever subscripting:

```zsh
producer | transformer | consumer
local -a stages=( "${pipestatus[@]}" )
local stage
for stage in "${stages[@]}"; do
  if (( stage != 0 )); then
    print -ru2 -- "pipeline stage failed with status $stage"
    return 1
  fi
done
```

The original pipeline's `$?` and `pipestatus` can be overwritten by subsequent commands or assignments. **Capture `pipestatus` as part of the declaration, on the very next line:** the expansion occurs before `local` runs. Do not insert a standalone `local -a stages`, `print`, test, or assignment before reading it. If you need both the aggregate pipeline result and individual stages, design the capture explicitly; two successive commands do not preserve both special values. Sources: [zsh parameters: `pipestatus`](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [zsh options: `PIPE_FAIL`](https://zsh.sourceforge.io/Doc/Release/Options.html).

### Command Substitution

Use `$(command)` rather than backticks. In zsh, command substitution often removes trailing newlines; don't use it to carry arbitrary binary data, filenames containing newlines, or NUL-delimited records through scalar variables.

```zsh
# Preferred, with failure preserved:
if revision=$(git -C "$repo" rev-parse --short HEAD); then
  print -r -- "$revision"
else
  print -ru2 -- "error: could not read revision of $repo"
  return 1
fi
```

Avoid blindly building a `for` loop from a command's whitespace-separated output:

```zsh
# Bad: filenames cannot be safely reconstructed from line-oriented output.
for file in $(find "$root" -type f); do
  process_file "$file"
done
```

Use native globs for small bounded trees or a `find -exec` traversal for arbitrary filenames. The documented `$(<file)` and `$(cat file)` forms are not general replacements for a streaming read loop. See [zsh command substitution and parameter expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html).

### Test, `[[ ... ]]`, and Arithmetic

Prefer `[[ ... ]]` over `[ ... ]` in intentionally zsh-specific scripts. It handles strings, file tests, regular expression matching, and pattern matching with zsh rules. Preserve the distinction between conditions and commands.

```zsh
[[ -d $directory ]]               # Directory exists
[[ -L $entry ]]                   # Symbolic link
[[ -f $file && -r $file ]]        # Readable regular file
[[ -z $name ]]                   # Empty string
[[ $name == *.tar.gz ]]          # Pattern match
[[ $name == "$expected_name" ]] # Exact string equality
(( count > 0 ))                   # Arithmetic condition
```

Use `-eq`, `-lt`, and related operators only where appropriate; in `(( ... ))`, use arithmetic operators (`==`, `<`, `>=`). Arithmetic commands return **failure** when the expression evaluates to zero. Therefore:

```zsh
# Avoid as a standalone status-sensitive command:
(( count++ ))   # Status depends on the OLD value of count.

# Prefer when used only for mutation:
count=$(( count + 1 ))
```

`[[ ... =~ ... ]]` regex behavior, captured groups, and available regex engines depend on zsh options/modules; do not copy `BASH_REMATCH` logic without porting it. Source: [zsh conditional expressions](https://zsh.sourceforge.io/Doc/Release/Conditional-Expressions.html), [arithmetic evaluation](https://zsh.sourceforge.io/Doc/Release/Arithmetic-Evaluation.html), [shell grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html).

### Testing Strings and Unset Parameters

Distinguish **unset** from **set to empty** when that matters. A zero-length string isn't a missing configuration, and an empty file isn't necessarily a failure.

```zsh
# Empty or unset string:
if [[ -z $name ]]; then
  print -ru2 -- 'error: missing name'
  return 2
fi

# Variable exists, even if its value is empty:
if (( ${+name} )); then
  print -r -- 'name was supplied'
fi

# Default only when unset (not when set to empty):
label=${label-default}

# Default when unset OR empty:
label=${label:-default}
```

Use `${variable:?message}` for a genuinely mandatory parameter when a hard expansion error is desirable, but understand that it can terminate a noninteractive script abruptly. For user-facing scripts, an explicit check usually yields better diagnostics. Source: [zsh parameter expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html).

### Parameters and Expansion

Zsh provides expansion flags for specific transformations. Use them when they remove a meaningful external dependency and stay easy to read. Do not pile ten flags into one substitution to win a code-golf contest.

```zsh
local filename='/tmp/Example File.txt'
print -r -- "${filename:t}"   # Base name: Example File.txt
print -r -- "${filename:h}"   # Head/directory: /tmp
print -r -- "${filename:r}"   # Remove final extension
print -r -- "${filename:e}"   # Final extension

local text='first:second:third'
local -a fields
fields=( "${(@s/:/)text}" )

local raw='a b * ?'
print -r -- "${(q)raw}"       # Shell-quoted representation, useful for diagnostics
```

Zsh's `:h`, `:t`, `:r`, and `:e` filename modifiers are concise but are **string operations**, not filesystem truth. Do not use `${path:A}` or `${path:P}` as a security barrier against symlink races. Distinguish `${(q)value}` shell-escaping for a representation from safely passing the original `"$value"` as one argument. Sources: [zsh filename modifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [zsh parameter expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html).

Explicit splitting and joining are preferable to relying on current `IFS` or `SH_WORD_SPLIT`:

```zsh
local csv_like='alpha:beta:gamma'
local -a pieces
pieces=( "${(@s/:/)csv_like}" )

local joined="${(j/:/)pieces}"
```

This is *not* a CSV parser: quotes, escapes, and embedded separators require a proper parser. For newline-delimited text, `${(f)value}` can be convenient; it is **not** a safe filename protocol because a filename may contain a newline. Zsh provides `${(0)value}` for NUL splitting in appropriate contexts, but ordinary shell variables and command substitution are poor containers for arbitrary binary streams. Prefer a streaming external command protocol when data integrity matters. Sources: [zsh parameter expansion flags](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Scripting OS X: scripting zsh](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

### Globbing

Zsh's filename generation is substantially richer than Bash's. Use it when pattern complexity remains readable, and when filesystem scale is bounded. Know the defaults:

```zsh
setopt nomatch       # Native default: unmatched globs are errors.

local -a log_files
log_files=("$log_dir"/*.log(N))   # (N): permit zero matches
local -a directories
directories=("$root"/*(/N))      # (/): directories; (N): no-match allowed
local -a files
files=("$root"/*(.N))           # (.): plain files
```

Glob qualifiers are appended to the **unquoted glob portion**. Quoting `"$root"` protects the directory prefix; the unquoted `*.log(N)` is what expands. Quoting the *entire* pattern suppresses filename generation:

```zsh
# Bad: literal pattern, not filename generation.
local -a files=("$root/*.log")

# Good:
local -a files=("$root"/*.log(N))
```

Common qualifiers:

| Qualifier | Meaning |
| --- | --- |
| `(N)` | A glob may match nothing |
| `(D)` | Include dotfiles in matching |
| `(.)` | Plain/regular files |
| `(/)` | Directories |
| `(@)` | Symbolic links |
| `(*)` | Executable regular files |
| `(om)` / `(Om)` | Sort by modification time ascending/descending |
| `(on)` / `(On)` | Sort by name ascending/descending |
| `(-.)` | Follow symlinks for file-type testing (use only when intended) |

Avoid relying on subtleties of implicit sorting or dotfile inclusion. If file order matters to correctness, specify it; if recursive traversal matters, test recursion and symlinks. `**/` is zsh recursive directory matching, not a universal POSIX pattern:

```zsh
local -a scripts
scripts=("$root"/**/*.zsh(.N))
```

For large trees or exact type/permission filters, `find` is often a better fit. Do not `rm -rf` the result of a broad glob without first validating the resolved target and match set. Sources: [zsh filename generation and glob qualifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [zsh guide: glob qualifiers](https://zsh.sourceforge.io/Guide/zshguide05.html), [Scripting OS X: miscellaneous zsh features](https://scriptingosx.com/2019/07/moving-to-zsh-part-7-miscellanea/).

### Extended Globs and Pattern Matching

`EXTENDED_GLOB` enables zsh-specific pattern operators. Prefer simple patterns first. Turn on the option **locally** where needed:

```zsh
is_log_name() {
  emulate -L zsh
  setopt extended_glob

  # (#i) makes this pattern case-insensitive within the test.
  [[ $1 == (#i)*.log ]]
}
```

The pattern above is intentionally nonportable. Before adopting a complex extended glob, write tests for empty folders, unexpected dotfiles, nested paths, symlinks, and special characters. Do not use regex, zsh glob, and `find` expressions interchangeably: they have different languages. Sources: [zsh pattern syntax](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html).

### Arrays

**Use arrays for argument lists, not space-delimited strings.** Native zsh indexed arrays start at **1** unless compatibility options change this. Avoid making index assumptions unnecessarily.

```zsh
local -a targets
# Elements with spaces remain single elements.
targets=("/tmp/one file" '/tmp/other-file')

print -r -- "${#targets[@]}" # Number of elements
print -r -- "${targets[1]}"   # First element in native zsh

local target
for target in "${targets[@]}"; do
  process_target "$target" || return
done
```

When passing arguments to another command, **use** `"${array[@]}"`. It expands to zero arguments for an empty array and preserves each array element as one argument. Never turn a command line into one string and then try to split it back:

```zsh
# Good:
local -a args=(--verbose --output "$output_path")
compiler "${args[@]}" "$input_path"

# Bad:
local args_string="--verbose --output $output_path"
compiler $args_string "$input_path"
```

A zsh array is not a Bash array. Avoid porting `array[0]`, Bash `${array[@]:0:2}` slicing, or Bash `mapfile` without reviewing the native zsh semantics. Sources: [zsh parameters: arrays](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [zsh expansion: array substitutions](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Scripting OS X: zsh arrays](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

For copying positional parameters:

```zsh
local -a forwarded
forwarded=("$@")
external_tool "${forwarded[@]}"
```

Do not use `eval` to reconstruct argument lists. Arrays solve the problem directly.

### Associative Arrays

Use `typeset -A` for a small map where keys and values are strings and nesting is not required:

```zsh
local -A service_ports
service_ports=(
  [http]=80
  [https]=443
)

print -r -- "${service_ports[https]}"

local key
for key in "${(@k)service_ports}"; do
  print -r -- "$key=${service_ports[$key]}"
done
```

`(k)` selects keys, `(v)` values, and `(kv)` key/value pairs. Iteration order should not be relied upon. If order matters, maintain a separate ordered array of keys. Use explicit key lookup checks if values may be empty: `[[ -n $map[$key] ]]` does **not** distinguish an absent key from a present empty value.

Do not use zsh maps as a substitute for JSON/YAML/plist parsing. Nested records, escaping, stable serialization, and complex data structures favor a general-purpose language. Sources: [zsh associative array parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [Scripting OS X: associative arrays](https://scriptingosx.com/2019/11/associative-arrays-in-zsh/).

### Arithmetic

Use `(( ... ))` for conditions and `$(( ... ))` for values. Name units and validate external numeric strings before arithmetic. Shell arithmetic has its own base and integer rules; do not treat it as a safe arbitrary-precision calculator.

```zsh
local -i retry_count=0
local -i max_retries=3

while (( retry_count < max_retries )); do
  if perform_operation; then
    return 0
  fi
  retry_count=$(( retry_count + 1 ))
done
return 1
```

Do not assume `(( retry_count++ ))` returns success as a command. Arithmetic uses zero/nonzero truth semantics in command context. For decimal parsing, explicitly reject malformed inputs rather than relying on incidental arithmetic coercion. Source: [zsh arithmetic evaluation](https://zsh.sourceforge.io/Doc/Release/Arithmetic-Evaluation.html), [zsh parameter types](https://zsh.sourceforge.io/Doc/Release/Parameters.html).

### Reading Input

Use `IFS= read -r` for **text lines** so backslashes and leading/trailing whitespace are preserved:

```zsh
local line
while IFS= read -r line || [[ -n $line ]]; do
  process_line "$line" || return
done < "$input_file"
```

The `|| [[ -n $line ]]` handles a final non-newline-terminated text line. If the input can contain NUL bytes, arbitrarily large records, or invalid text encodings, use an appropriate binary-safe tool instead. Do not parse filenames with `for f in $(ls ...)`, `cut` on `ls -l`, or `while read` of newline-separated `find` results.

For arbitrary filenames, use a `find -exec` command that passes a path as an argument, without parsing text:

```zsh
find "$root" -type f -name '*.log' -exec /usr/bin/printf '%s\n' '{}' \;
```

This demonstration still *prints* newline-delimited names, so it is not a safe intermediate protocol. For processing files, invoke a program through `-exec ... '{}' +` with a defined per-argument contract, or use a consciously designed NUL-aware pipeline/reader. Sources: [zsh `read` builtin](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [POSIX find](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html), [GNU findutils manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html).

### Redirection and Process Substitution

Redirection is part of the script's data contract. Be explicit about whether files are truncated, appended, or overwritten.

```zsh
printf '%s\n' "$data" > "$output_file"    # Replace
printf '%s\n' "$data" >> "$log_file"     # Append
run_tool > "$stdout_file" 2> "$stderr_file"
```

Zsh's `MULTIOS` may interpret repeated redirections as implicit `tee` or `cat`. Code ported from Bash must not assume `command >a >b` merely discards the first redirection. Disable or avoid `MULTIOS` deliberately if that behavior matters. Prefer an explicit `tee` pipeline when duplication is intended:

```zsh
producer | tee "$log_file"
```

Process substitution `<(...)` and `>(...)` can be convenient, but introduces subprocess and lifetime behavior. Do not use it where exit status or cleanup of its producer must be guaranteed without additional handling. Sources: [zsh redirection](https://zsh.sourceforge.io/Doc/Release/Redirection.html), [options: MULTIOS](https://zsh.sourceforge.io/Doc/Release/Options.html), [expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html).

### Traps and Cleanup

Use explicit cleanup for temporary files, directories, and processes, including failure and interruption. Know whether you are exiting the script, returning from a function, or leaving a subshell. Prefer a narrow cleanup owner.

```zsh
work_with_temporary_directory() (
  emulate -R zsh

  local work_dir
  work_dir=$(mktemp -d) || return 1
  trap 'rm -rf -- "$work_dir"' EXIT

  # All paths created here are within this freshly allocated directory.
  process_in_directory "$work_dir"
)
```

The function body in `(...)` executes in a subshell; its `EXIT` trap is scoped to that process. Using `rm -rf` is justified here only when `mktemp -d` succeeded and the directory is a newly owned, uniquely allocated work directory. If an input string determines the deletion target, this pattern is **not** safe.

Zsh also supports `TRAPEXIT`/`TRAPINT` functions and `always` blocks. Prefer one cleanup mechanism per resource owner; nested traps and overwriting a caller's traps are easy to get wrong. If using `always`, verify behavior under parsing errors, `return`, explicit `exit`, and signals; not every failure is recoverable. Sources: [zsh traps](https://zsh.sourceforge.io/Doc/Release/Functions.html), [zsh `always` grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html), [zsh builtins](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html).

For signal handling, do not turn SIGINT into an uninterruptible retry loop. Ensure child processes terminate or are explicitly reaped; test Ctrl-C during subprocess execution, not only during shell builtins.

### Sourcing, Autoloading, and Modules

A sourced file runs within the caller's shell, and autoloaded functions are resolved through `fpath`. Use source for small, explicit libraries; autoload for separately maintained interactive functions.

```zsh
# ~/.zshrc, after adding a trusted function directory to fpath:
fpath=("$HOME/.config/zsh/functions" "${fpath[@]}")
autoload -Uz my_prompt_helper
```

`-U` suppresses alias expansion when reading a function definition; `-z` selects native zsh function loading style. The function file must be named after the function and should be trusted and owned by the user. Do not put writable-by-others directories in the function search path. Source: [zsh functions](https://zsh.sourceforge.io/Doc/Release/Functions.html), [Scripting OS X: aliases and functions](https://scriptingosx.com/2019/07/moving-to-zsh-part-4-aliases-and-functions/).

Use `zmodload` for a documented need (for example, a zsh-provided module), not by loading every module at startup. Check availability, version, and side effects. Avoid `zcompile` as a default optimization; measure startup first. Sources: [zsh modules](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html), [zsh builtin commands](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html).

### `eval` and Code Construction

**Avoid `eval`.** It parses data as shell code and turns quoting errors into command injection opportunities. Arrays preserve argument boundaries without evaluating strings.

```zsh
# Bad: untrusted text becomes shell syntax.
eval "tool $user_options"

# Good: build an argument array.
local -a arguments=(--mode safe)
arguments+=(--output "$output_file")
tool "${arguments[@]}"
```

Do not source downloaded files or use `curl ... | zsh` as a standard installation mechanism. Review and pin dependencies; separate data formats from code. Parameter `(q)` is for quoting a representation, not a justification to build an eval-based command runner. Sources: [zsh shell builtins: eval](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [zsh expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Google shell evaluation guidance](https://google.github.io/styleguide/shellguide.html#eval).

## Aliases

### Aliases vs Functions

**Use aliases only for short interactive conveniences. Use functions for logic, parameters, conditional behavior, or reusable scripts.** Aliases are expanded during parsing, not as normal runtime function calls. They can interact with reserved words and caller parsing in surprising ways.

```zsh
# Appropriate in ~/.zshrc:
alias ll='ls -lah'
alias gstatus='git status --short'

# Better as a function when arguments or logic are involved:
repo_status() {
  emulate -L zsh
  git -C "$1" status --short
}
```

Do not define aliases in application scripts or libraries unless the explicit purpose is to configure an interactive zsh environment. Prefer full command names inside scripts so diagnostics and command resolution are predictable. `alias rm='rm -i'` is not a substitute for destructive-operation safety; scripts and noninteractive commands may not expand it. Sources: [zsh aliasing](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html), [Scripting OS X: aliases/functions](https://scriptingosx.com/2019/07/moving-to-zsh-part-4-aliases-and-functions/), [Google aliases guidance](https://google.github.io/styleguide/shellguide.html#aliases).

## Naming Conventions

### Function Names

Use lowercase words separated by underscores for script/library functions. Use a verb or verb phrase for actions and nouns for values. Existing zsh ecosystem functions, widgets, and completion functions sometimes follow other conventions; honor the established interface.

```zsh
validate_input() { ... }
write_manifest() { ... }
cleanup_work_dir() { ... }
```

Avoid a generic `process()`, `handler()`, or `helper()` when the function has one identifiable responsibility. Do not make every command an indirection layer. Completion definitions usually use leading underscores (e.g. `_mytool`), and ZLE widget names may follow hyphenated names; these are conventions for **different interfaces**, not ordinary function naming. Sources: [Google naming rules](https://google.github.io/styleguide/shellguide.html#naming-conventions), [zsh completion system](https://zsh.sourceforge.io/Doc/Release/Completion-System.html).

### Variable Names

Use lower_snake_case for locals and other script-internal values. Use uppercase for exported environment variables and existing conventional interfaces (`PATH`, `HOME`, `TMPDIR`, `XDG_CONFIG_HOME`). Constants may be uppercase when they truly are constant; don't capitalize every local variable.

```zsh
local input_file="$1"
local output_dir="$2"
local -i timeout_seconds=30
local -r config_basename='settings.conf'
```

Do not shadow zsh special parameters by accident. Names such as `path`, `status`, `pipestatus`, `argv`, `fpath`, `RANDOM`, and `SECONDS` have shell meanings; `path` is tied to `PATH`. **`status` is read-only** (an alias of `$?`), so even `local status=$?` fails at runtime. Use `rc` or `exit_code` for saved command statuses. Avoid reusing other special names for unrelated application data. Source: [zsh special parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html).

### Constants and Environment Variables

Only `export` what child processes need. `readonly` and `typeset -r` can protect invariants, but don't mark variables immutable when a legitimate lifecycle requires mutation.

```zsh
local -r archive_suffix='.tar.gz'
export LANG='en_US.UTF-8'  # Only if the task explicitly requires this locale.
```

Avoid overwriting a parent environment or leaving secrets in exported variables without a documented reason. Do not use global mutable state to pass data between unrelated functions. Sources: [zsh parameters and typeset](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [Google constants/environment](https://google.github.io/styleguide/shellguide.html#constants-environment-variables-and-readonly-variables).

### Source Filenames

Choose a descriptive lower-kebab-case or lower_snake_case file name, consistently within a repository:

```text
scripts/check-config.zsh
scripts/build-release.zsh
functions/_project_completion
functions/choose_project
```

Distinguish scripts from sourced libraries and autoloadable functions. A file in `fpath` used for autoloading normally has the same basename as its function. Avoid globally sourced `common.zsh` files collecting unrelated operations. Source: [zsh functions](https://zsh.sourceforge.io/Doc/Release/Functions.html).

### Local Variables

Use `local` or `typeset` in functions; default to `local` for readability. Set explicit types where they prevent a real error:

```zsh
calculate_total() {
  emulate -L zsh
  # Callers must pass validated, nonnegative integer strings.
  local -i total=0
  local -i value

  for value in "$@"; do
    total=$(( total + value ))
  done
  print -r -- "$total"
}
```

Beware dynamic scoping: zsh functions can see certain caller-local parameters. Avoid relying on this to pass data, except where a documented zsh hook/completion API deliberately uses dynamically scoped parameters. Explicit arguments and results are the default. Use a subshell when the function must also isolate `cd`, environment mutations, or process state. Sources: [zsh functions and local scope](https://zsh.sourceforge.io/Doc/Release/Functions.html), [zsh parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html).

### Function Location

Place constants and small helpers before their callers; place the entry point last. Put distinctly reusable functions in small cohesive libraries. Do not create one file per trivial command just to keep line counts low.

```zsh
show_usage() { ... }
validate_arguments() { ... }
run_operation() { ... }
main() { ... }

main "$@"
```

### Main

**Executable scripts should expose a clear `main` and call it exactly once.** It should handle argument parsing, validation, invoking the main operation, and choosing the exit status. Helpers do the work; `main` should not become a 500-line dispatcher.

```zsh
main() {
  emulate -L zsh
  if (( $# != 2 )); then
    print -ru2 -- 'usage: sync-data.zsh SOURCE DESTINATION'
    return 2
  fi
  sync_data "$1" "$2"
}

main "$@"
```

A reusable file intended for `source` must **not** run `main` on import. Keep the library and executable separate, or use a documented and tested direct-execution guard. Sources: [Google main convention](https://google.github.io/styleguide/shellguide.html#main), [zsh functions](https://zsh.sourceforge.io/Doc/Release/Functions.html).

## Calling Commands

### Checking Return Values

Every external command that affects the script's correctness requires a conscious status policy. Some tools communicate expected states through nonzero statuses (for example, `grep` uses 1 for no match); others signal a genuine failure.

```zsh
if grep -Fq -- "$pattern" "$file"; then
  print -r -- 'matched'
else
  local rc=$?
  case $rc in
    (1) print -r -- 'no match' ;;
    (*) print -ru2 -- "error: grep failed ($rc)"; return "$rc" ;;
  esac
fi
```

Keep the error code if callers need it; report enough context to identify which action failed. Do not `|| true` broadly around a build, download, installer, or data migration. Do not ignore status because the program printed plausible output. Source: [Google: checking return values](https://google.github.io/styleguide/shellguide.html#checking-return-values), [zsh shell grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html).

### Builtins vs External Commands

Prefer shell builtins and direct parameter expansion for simple string/path operations. Prefer established external tools when they are clearer or substantially more efficient; measure rather than assuming fewer subprocesses always win.

```zsh
# Prefer in simple cases:
local name="${filename:t}"
local extension="${filename:e}"
local text="${text//old/new}"

# Avoid unnecessary subprocesses:
name=$(basename "$filename")
```

`basename` and `${filename:t}` do not necessarily have identical behavior for every edge case (such as empty strings, slash-only paths, and suffix removal). Choose based on the required contract and test boundary cases. Source: [zsh filename modifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Google builtins guidance](https://google.github.io/styleguide/shellguide.html#builtin-commands-vs-external-commands).

### Option-Safe Arguments

Always preserve each dynamic path or argument as a single word. Use `--` with external commands **when documented to support it**. Some macOS/BSD utilities and third-party commands interpret options differently.

```zsh
rm -- "$specific_file"
mkdir -p -- "$directory"
```

Do not blindly rely on `--` for every program; confirm it is supported on macOS and Linux versions in scope. If a command does not support `--`, use an appropriate explicit path, such as `./-filename`, or another documented interface. Do not embed the option terminator inside a variable of concatenated arguments. Source: [POSIX utility conventions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html), [Scripting OS X: cross-shell migration](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

### Command Detection and Version Checks

Resolve external commands explicitly, and verify features where needed:

```zsh
if ! command -v git >/dev/null 2>&1; then
  print -ru2 -- 'error: git is required'
  return 127
fi

git --version
```

Do not treat a successful `command -v` as proof that the command has the desired version, architecture, permissions, network connectivity, or behavioral flags. On macOS, developer tools may be represented by `xcrun` shims. Use `xcrun --find` for Xcode-tool resolution where appropriate. Sources: [zsh `whence` and `command` builtins](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [Apple xcrun documentation](https://keith.github.io/xcode-man-pages/xcrun.1.html).

### Working Directories and Paths

Do not assume callers execute a script from its own directory. Determine paths from explicit arguments, configuration, or a clearly documented script-relative policy. Do not conflate `PWD` with a resolved physical directory containing no symlinks.

```zsh
# Prefer when relative to the script's location is intentionally required:
script_dir="${0:A:h}"
```

`$0` can differ when the file is sourced, invoked through wrappers, or used with shell options that change function argument zero. For a reusable library, provide its directory explicitly or derive it through a tested interface. Avoid silently running `cd` in a sourced function. Source: [zsh parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [zsh expansion and modifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html).

## Interactive Configuration

**Interactive settings are a different product from executable scripts.** Completion, prompts, ZLE, history, and terminal styling belong in interactive startup files; they must not leak into noninteractive automation.

### Startup Files

Zsh processes startup files according to whether the shell is login and/or interactive, subject to `RCS`, `GLOBAL_RCS`, `ZDOTDIR`, and installation-specific system files. Native zsh reads them in this general sequence:

| File | When loaded | Suggested role |
| --- | --- | --- |
| `/etc/zshenv`, then `$ZDOTDIR/.zshenv` | Nearly every shell invocation | Only essential, silent environment setup |
| `/etc/zprofile`, then `$ZDOTDIR/.zprofile` | Login shells, before zshrc | Login-only environment setup |
| `/etc/zshrc`, then `$ZDOTDIR/.zshrc` | Interactive shells | Prompt, completion, aliases, ZLE, interactive tools |
| `/etc/zlogin`, then `$ZDOTDIR/.zlogin` | Login shells, after zshrc | Rare post-login tasks |
| `$ZDOTDIR/.zlogout`, then `/etc/zlogout` | Login shell exit | Rare logout work |

`ZDOTDIR` defaults to the home directory if unset. System files may live under other distribution-specific directories or be wired through `/etc` symlinks. System `/etc/zshenv` handling has exceptions when special invocation flags or privileged/restricted settings are used; test the actual host. Sources: [zsh startup files](https://zsh.sourceforge.io/Doc/Release/Files.html), [zsh FAQ: startup placement](https://zsh.sourceforge.io/FAQ/zshfaq03.html), [Scripting OS X: configuration files](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/), [ArchWiki: Zsh](https://wiki.archlinux.org/title/Zsh).

**Rules:**

- Keep `.zshenv` tiny, silent, and safe to run on every script invocation. Never start programs, call `compinit`, print banners, query the network, or load interactive frameworks there.
- Keep `.zprofile` for login-session environment values. Do not duplicate all of `.zshrc` by sourcing it here; an interactive login shell already reads both.
- Put interactive UI and shortcuts in `.zshrc`.
- Keep `.zlogin` and `.zlogout` empty unless a concrete login-only requirement exists.
- Do not expect `cron`, `systemd`, `launchd`, or an editor's task runner to read your interactive `.zshrc`.
- Do not assume a shell is interactive just because it runs within a terminal app.

You can inspect mode using `[[ -o interactive ]]` and `[[ -o login ]]`. Use fresh shells to test:

```sh
zsh -c 'print -r -- "noninteractive: $options[interactive]"'
zsh -ic 'print -r -- "interactive: $options[interactive]"'
zsh -lc 'print -r -- "login: $options[login]"'
zsh -lic 'print -r -- "login+interactive: $options[login] $options[interactive]"'
```

Interactive tests may require a controlling terminal; automated tests should supply one explicitly or avoid asserting prompt/editor behavior from a headless shell.

### `PATH` and the `path` Array

Zsh ties the exported colon-separated `$PATH` string to a native array named `$path`. Use the array to prepend or inspect directories without manually joining strings. Its elements are path entries, **not** filename glob matches.

```zsh
# In a controlled environment-setup file:
typeset -U PATH path  # Remove duplicate entries, preserving first occurrence.
path=("$HOME/.local/bin" "${path[@]}")
```

Only prepend directories that exist and that you deliberately trust. This changes which program a command will execute, so avoid adding writable-by-other-users directories before system paths. On macOS, login shell `path_helper` processing can later reorder PATH; place user configuration after that phase when required. Do not add the same path unconditionally every time a nested shell starts. Sources: [zsh special parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [zsh typeset: unique/tied parameters](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [zsh guide: PATH and path](https://zsh.sourceforge.io/Guide/zshguide02.html), [Scripting OS X configuration files](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/).

### A Minimal `.zshrc`

Start with plain zsh. Add frameworks only when they provide features you actually use. This minimal, auditable configuration illustrates a clean baseline:

```zsh
# ~/.zshrc -- interactive settings only.

# History: choose one synchronization policy.
HISTFILE="${ZDOTDIR:-$HOME}/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000
setopt HIST_IGNORE_DUPS HIST_IGNORE_SPACE INC_APPEND_HISTORY

# Enable expansion features only when intentionally used.
setopt INTERACTIVE_COMMENTS

# Directory for trusted, custom completion definitions:
if [[ -d "$HOME/.config/zsh/completions" ]]; then
  fpath=("$HOME/.config/zsh/completions" "${fpath[@]}")
fi

# One completion initialization, after finalizing fpath.
autoload -Uz compinit
compinit

# Simple native prompt. No subprocess for every prompt repaint.
PROMPT='%n@%m:%~%# '

# Interactive conveniences:
alias ll='ls -lah'
```

Before sharing a configuration, test its behavior on clean macOS and Linux profiles. Completion may refuse an insecure `fpath` directory, by design. Do **not** bypass that by forcing unsafe initialization. Sources: [zsh completion](https://zsh.sourceforge.io/Doc/Release/Completion-System.html), [zsh prompt expansion](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html), [Scripting OS X: config files](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/).

### Completion

Zsh's completion system can complete commands, flags, file types, directory paths, subcommands, and arguments. Use `compinit` once after `fpath` has been finalized:

```zsh
fpath=("$HOME/.config/zsh/completions" "${fpath[@]}")
autoload -Uz compinit
compinit

zstyle ':completion:*' menu select
zstyle ':completion:*' matcher-list '' 'm:{a-z}={A-Z}'
```

Store custom completion definitions as `_command` functions with a suitable `#compdef command` header. For example, a file named `_mytool`:

```zsh
#compdef mytool

# Contents of the autoloaded function file named _mytool:
_arguments \
  '--verbose[Show verbose diagnostics]' \
  '--output[Write output file]:file:_files' \
  '1:action:(build check clean)'
```

The completion example uses zsh's completion API; it is not a normal application entry point. Test it with actual cursor completion and multiple arguments. Keep completion functions fast: don't enumerate entire trees, invoke slow network requests, or start large language runtimes on each Tab press. Sources: [zsh completion system](https://zsh.sourceforge.io/Doc/Release/Completion-System.html), [Scripting OS X: completions](https://scriptingosx.com/2019/07/moving-to-zsh-part-5-completions/), [ArchWiki: Zsh completion](https://wiki.archlinux.org/title/Zsh).

`compinit` checks completion directories for insecure ownership and permissions. Run `autoload -Uz compaudit; compaudit` when investigating warnings. Fix directory permissions or remove untrusted entries instead of blindly using `compinit -u` (accept insecure directories) or `compinit -i` (ignore insecure entries). Do not place world-writable directories ahead of trusted completion definitions. [Official completion security documentation](https://zsh.sourceforge.io/Doc/Release/Completion-System.html).

Zsh's `bashcompinit` can support some Bash completion definitions, but it is not a general Bash runtime. Prefer native zsh completion when available. [Scripting OS X: Bash completion migration](https://scriptingosx.com/2019/07/moving-to-zsh-part-5-completions/).

### History

History is user data. Make persistence and sharing behavior predictable, especially across multiple terminal windows. The following options are a conservative starting point:

```zsh
HISTFILE="${ZDOTDIR:-$HOME}/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000
setopt HIST_IGNORE_DUPS HIST_IGNORE_SPACE INC_APPEND_HISTORY
```

Use either `INC_APPEND_HISTORY` (append commands incrementally) or a consciously selected `SHARE_HISTORY` policy (import/export across shells); do not turn on multiple overlapping history modes without understanding which behavior you want. Shared history can produce surprising cross-window command ordering. `HIST_IGNORE_SPACE` is not a secret-management tool: commands may still be recorded by terminal software, system audit tools, clipboard managers, or other processes. Never put passwords or long-lived tokens in shell command lines.

Sources: [zsh history options](https://zsh.sourceforge.io/Doc/Release/Options.html), [zsh history expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [ArchWiki: Zsh history](https://wiki.archlinux.org/title/Zsh), [Scripting OS X: shell options](https://scriptingosx.com/2019/06/moving-to-zsh-part-3-shell-options/).

### Prompts

Keep prompts readable, responsive, and free of accidental code execution. Zsh has native prompt escapes; prefer them over invoking external programs every time a prompt appears:

```zsh
PROMPT='%n@%m:%~%# '
RPROMPT='%?'
```

Common prompt escapes include `%n` user, `%m` short host, `%~` working directory with named-directory substitution, `%#` privilege-appropriate prompt marker, and `%?` previous status. `RPROMPT` draws a right-side prompt when supported by the terminal. Keep status meanings legible without color. For colors, use zsh's `colors` helper or documented `%F{...}`/`%f` escapes, not raw terminal sequences without proper nonprinting delimiters. Source: [zsh prompt expansion](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html), [Scripting OS X: prompt configuration](https://scriptingosx.com/2019/07/moving-to-zsh-06-customizing-the-zsh-prompt/).

**Avoid `PROMPT_SUBST` unless the prompt is fully controlled and its substitutions are intentional.** Prompts built from untrusted working-directory or repository metadata can become a code-evaluation boundary; don't naively interpolate arbitrary text into an eval-like prompt expression. Expensive Git status queries should be cached or measured before being attached to every prompt redraw. Sources: [zsh prompt substitution](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html), [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html).

### ZLE

Zsh's native command-line editor, the **Zsh Line Editor (ZLE)**, is programmable. Its widgets handle key input and editing; this is not the same as shell function execution during a script.

```zsh
# In ~/.zshrc: make Ctrl-P perform history search backward.
bindkey '^P' history-beginning-search-backward
```

You can define a widget using a function, then register it with `zle -N`:

```zsh
insert_timestamp() {
  LBUFFER+="$(date '+%Y-%m-%d')"
}
zle -N insert_timestamp
bindkey '^X^T' insert_timestamp
```

This example invokes external `date` on a keypress, not on every redraw. It is interactive-only; ensure keys are free in the user's selected keymap and terminal. When adding a custom widget, test cursor placement, multiline editing, selection, Unicode, undo behavior, and terminal resize. Do not overwrite built-in bindings without considering Emacs/Vi keymaps. Sources: [Zsh Line Editor](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html), [zsh guide: ZLE](https://zsh.sourceforge.io/Guide/zshguide04.html).

### Plugins, Themes, and Startup Cost

Frameworks and plugin managers are optional dependencies. Prefer a small auditable `.zshrc` over installing a broad plugin ecosystem when only completion and a prompt are required. If using a framework:

- Pin or document its version and update policy.
- Review code that executes at shell startup, particularly scripts sourced from repositories.
- Keep completion directories owned by the appropriate account and not group/world-writable.
- Measure startup time with and without plugins; use `zprof` or repeatable cold/warm runs if needed.
- Avoid repeated shell initialization, duplicated `compinit`, nested frameworks, and per-prompt network calls.
- Keep secret material out of plugin configuration and debug logs.

Use `zsh -f` to compare baseline behavior, but recognize that it is not a full security sandbox. Sources: [zsh startup files](https://zsh.sourceforge.io/Doc/Release/Files.html), [zsh profiling module](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html), [ArchWiki: Zsh configuration](https://wiki.archlinux.org/title/Zsh), [Scripting OS X: configuration](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/).

## macOS and Linux

### macOS

Apple made zsh the default interactive shell starting with macOS Catalina. On a standard installation, `/bin/zsh` is available without Homebrew. However, Apple's system copy is not necessarily the same as the newest upstream zsh; use `zsh --version` and confirm the exact path with `command -v zsh`. Source: [Apple: change the default shell](https://support.apple.com/guide/terminal/change-the-default-shell-trml113/mac), [Scripting OS X: moving to zsh](https://scriptingosx.com/2019/06/moving-to-zsh/).

**Path selection:** Apple Silicon and Intel Macs can have different third-party prefixes. For Homebrew, the default Apple Silicon prefix is commonly `/opt/homebrew`, and the default Intel prefix is commonly `/usr/local`. Do not hardcode these as universally correct; detect the installation or use a supplied executable path. The shell itself runs natively on the host architecture where supplied, but native versus Rosetta execution can affect executable resolution and library architectures. Check actual architecture and selected binaries before invoking cross-architecture tools. Sources: [Homebrew installation](https://docs.brew.sh/Installation), [Apple developer architecture guidance](https://developer.apple.com/documentation/apple-silicon), [Scripting OS X: shell configuration](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/).

**Login environment:** macOS system startup files may invoke `/usr/libexec/path_helper` to assemble a path from `/etc/paths` and `/etc/paths.d`. As a result, command lookup can differ between login and non-login shells, and a path you prepend early may later be reordered. Do not add a second `path_helper` invocation to `.zshrc`. Inspect the system files and effective environment when diagnosing. Sources: [Scripting OS X: configuration files](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/), [Apple path_helper manual](https://www.manpagez.com/man/8/path_helper/).

**Automation:** LaunchAgents, LaunchDaemons, Xcode build phases, SSH remote commands, and `cron` can invoke scripts with different working directories and environments. A script with `#!/bin/zsh` is not guaranteed to inherit your interactive shell's Homebrew PATH, aliases, or functions. Supply paths explicitly, set a controlled environment, and capture stderr. Use `launchctl`/`launchd` for persistent or scheduled macOS services, rather than relying on a terminal window to stay open. Sources: [Apple launchd overview](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html), [Apple: custom build scripts](https://developer.apple.com/documentation/xcode/writing-custom-build-scripts), [Scripting OS X: shell migration](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

**BSD utilities:** macOS versions of `date`, `sed`, `stat`, `find`, `xargs`, `cp`, and `readlink` may differ from GNU versions. Examples:

```text
GNU sed:     sed -i 's/old/new/g' file
BSD sed:     sed -i '' 's/old/new/g' file

GNU stat:    stat -c '%s' file
macOS stat:  stat -f '%z' file
```

Do not insert platform-specific flags into one 'portable' command unless you have selected and tested the correct branch. Prefer shell builtins and portable command subsets where practical. Do not assume tools installed via Homebrew replace system utilities in noninteractive PATH. Sources: [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html), [macOS sed man page](https://www.manpagez.com/man/1/sed/), [GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/).

**Recovery and installation:** Do not assume zsh exists or is usable in every macOS Recovery, installer, or minimal environment. Explicitly test the actual target image; for maximum compatibility in early installation contexts, a small POSIX `sh` script may be better. Scripting OS X specifically warns about using zsh scripts in some Recovery/install contexts. Source: [Scripting OS X: on the shebang](https://scriptingosx.com/2017/10/on-the-shebang/), [Scripting OS X: scripts and macOS](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/).

### Linux

Zsh is usually optional on Linux, and a distribution may not install it by default. Document it as a dependency or provide an installer step, rather than assuming it is present on all hosts or containers.

```sh
# Examples; choose the host's package manager.
sudo pacman -S zsh       # Arch Linux
sudo apt install zsh     # Debian/Ubuntu
sudo dnf install zsh     # Fedora
```

Package names and repository versions can change; use distribution packaging when possible and verify the exact version with `zsh --version`. Avoid replacing `/bin/sh` with zsh. Linux service scripts and init jobs should not depend on interactive rc files. Sources: [ArchWiki: Zsh](https://wiki.archlinux.org/title/Zsh), [Debian zsh package](https://packages.debian.org/stable/zsh), [Fedora zsh package](https://packages.fedoraproject.org/pkgs/zsh/zsh/).

**Default shell:** Use `chsh -s "$(command -v zsh)"` only after confirming the selected binary appears in `/etc/shells` and the account-management policy permits the change. On shared or managed hosts, shell selection may be controlled by LDAP, PAM, or another account service. Do not edit `/etc/passwd` directly. A different default login shell does not change the shebang of existing scripts. Sources: [ArchWiki: command-line shell](https://wiki.archlinux.org/title/Command-line_shell), [ArchWiki: Zsh](https://wiki.archlinux.org/title/Zsh).

**Distribution configuration:** Arch, Debian, Fedora, and other distributions can install global zsh startup files, completion directories, and supplementary packages in different locations. Inspect `/etc/zsh*`, package-provided `$fpath`, and `compinit` results on the target host rather than copying an assumed path. The [ArchWiki Zsh page](https://wiki.archlinux.org/title/Zsh) documents Arch-specific integration, global startup files, completion, history, and common configuration choices. The upstream [startup-file manual](https://zsh.sourceforge.io/Doc/Release/Files.html) defines zsh's behavior independently of a distribution.

**Linux service environments:** With `systemd`, run a specific executable or interpreter and supply any required `Environment=`/`EnvironmentFile=` entries. `ExecStart=` is not implicitly parsed by zsh; shell operators, redirects, and globs will not work there unless a shell is explicitly invoked. Run service commands without relying on an interactive terminal or shell aliases. Source: [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html), [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html).

### Portability Between Platforms

The zsh language can run on both platforms, but **the utilities and deployment environment are part of the contract**. Do not claim cross-platform support because `zsh -n` passes on one operating system.

| Concern | macOS | Linux |
| --- | --- | --- |
| System zsh | Usually `/bin/zsh` | Distribution dependent; may be absent |
| Typical third-party prefixes | `/opt/homebrew`, `/usr/local` depending on setup | `/usr`, `/usr/local`, user-specific paths |
| Core tools | Commonly BSD variants | Commonly GNU variants, but not universally |
| Login/PATH configuration | `path_helper` and Apple-specific global files | Distribution `/etc` conventions |
| Services | `launchd` | Commonly `systemd`, sometimes other init systems |
| User config | `~/.zshrc` unless `ZDOTDIR` differs | Same native zsh semantics |
| Architecture | arm64 and x86_64; Rosetta may affect chosen binaries | x86_64, aarch64 and other architectures depend on packages |
| Filesystem | Often case-insensitive by default, but configurable | Often case-sensitive, but filesystem dependent |

Use runtime detection only when behavior truly differs:

```zsh
case "$(uname -s)" in
  (Darwin) platform=macos ;;
  (Linux)  platform=linux ;;
  (*)      print -ru2 -- 'error: unsupported operating system'; return 2 ;;
esac
```

Do not use `uname -m` alone to decide installation prefixes, package manager, or whether a process is under Rosetta. Test what matters: executable presence, version, path, capabilities, and required libraries. Consider filenames with spaces, non-ASCII characters, case collisions, and symlinks on both systems. Sources: [Scripting OS X: macOS shells](https://scriptingosx.com/macos-terminal-and-shell/), [ArchWiki Zsh](https://wiki.archlinux.org/title/Zsh), [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html).

### Bash Migration Checklist

When replacing `#!/bin/bash` with `#!/bin/zsh`, inspect the script **line by line** for these differences:

1. **Array offsets:** Bash `array[0]` is not native zsh's first element. Verify slicing, last-element access, sparse arrays, and associative indexing.
2. **Word splitting:** zsh normally preserves unquoted scalar substitutions. Do not enable `SH_WORD_SPLIT` globally as a shortcut; use explicit arrays or split flags.
3. **Globs:** native zsh `NOMATCH` errors; Bash may pass literal patterns. Replace `shopt -s nullglob/globstar/extglob` idioms with intentionally designed zsh patterns/options.
4. **Parameter substitutions:** Bash `${var,,}`, `${var^^}`, `BASH_REMATCH`, and some `${...}` forms do not have identical zsh counterparts. Use verified zsh modifiers, flags, and regex contracts.
5. **Shell builtins:** `mapfile`, `readarray`, `shopt`, `declare -n`, `compgen`, `complete`, `PROMPT_COMMAND`, and `bind` are not native zsh interfaces.
6. **Startup:** Bash's `.bash_profile`/`.bashrc` layout is not zsh's `.zprofile`/`.zshrc`/`.zshenv` sequence.
7. **Completion/editor:** Bash completion and Readline bindings are not drop-in ZLE/compsys configuration.
8. **Error behavior:** Recheck `set -e`, `pipefail`, subshells, arithmetic statuses, trap inheritance, and output redirection.
9. **External utilities:** A Bash script on Linux may implicitly depend on GNU command flags unavailable on macOS.
10. **Testing:** Compare observable behavior against the original script, including errors, zero matches, spaces, signals, cleanup, and repeated execution.

`emulate bash` is not a replacement for an actual Bash interpreter, and shell emulation should not be used to conceal an unreviewed migration. Sources: [Scripting OS X: scripting migration](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/), [zsh emulation](https://zsh.sourceforge.io/Doc/Release/Invocation.html), [zsh FAQ: compatibility](https://zsh.sourceforge.io/FAQ/zshfaq02.html).

## Security, Testing, and Performance

### Security

Treat shell scripts as privileged glue code with particularly fragile data/code boundaries.

**Require:**

- Quote dynamic arguments; use arrays for argument lists; never construct executable shell source from untrusted values.
- Validate paths and input formats at trust boundaries. Do not accept arbitrary deletion targets via environment variables without a documented safety policy.
- Use a uniquely created temporary directory, restricted permissions, and cleanup tied to its owner.
- Do not silently follow symlinks when copying, backing up, chowning, or deleting sensitive files.
- Never depend on a string prefix check alone for a security-sensitive directory containment decision.
- Do not run downloaded configuration, completions, plugins, or code in a privileged shell.
- Do not log credentials, access tokens, private paths, or confidential data through `set -x`, prompts, history, or stderr.
- Prefer execution without privilege. For privileged operations, explicitly narrow and validate the work performed.
- Use `umask 077` for scripts that create private data, scoped carefully where other permission semantics are required.

```zsh
# Private temporary workspace:
local work_dir
work_dir=$(mktemp -d) || return 1
[[ -d $work_dir ]] || return 1
```

Never use a predictable filename as a substitute for `mktemp`, and never run an unguarded `rm -rf "$possibly_empty_variable"` pattern. Validate and scope destructive operations, including what happens if a variable is empty, `/`, relative, a symlink, or changes concurrently. Sources: [zsh parameters and quoting](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Google shell style: eval](https://google.github.io/styleguide/shellguide.html#eval), [OWASP: OS command injection](https://owasp.org/www-community/attacks/Command_Injection).

### Testing

A parser check is necessary, not sufficient. Build tests around **observable behavior and realistic failure modes**, not just successful invocations. At a minimum, test:

- Correct output and exit status for valid arguments.
- Missing, unknown, duplicated, and malformed arguments.
- Empty directories/files and absent optional matches.
- Paths containing spaces, leading hyphens, Unicode, and (where relevant) newline characters.
- Empty arrays and arrays containing empty strings.
- Files/links with unexpected types and permissions.
- External command missing, failing, or returning a nonfatal no-match status.
- Partial writes, interrupted execution, cleanup, and repeatability.
- macOS and Linux utility differences, if the script promises both.
- A clean shell, a customized interactive shell, and a sourced-library context when applicable.

For script checks:

```sh
zsh --version
zsh -n ./scripts/tool.zsh
zsh -f ./scripts/tool.zsh --help
```

For interactive config checks, use a **temporary `ZDOTDIR`** rather than modifying a developer's real dotfiles; test login, non-login, interactive, and noninteractive combinations separately. For functions, call them with `emulate -L zsh` and verify that changing their options does not alter the caller. Sources: [zsh invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html), [zsh startup](https://zsh.sourceforge.io/Doc/Release/Files.html), repository [testing standards](https://github.com/estyseesghosts/style-guides/blob/master/README.md).

An agent reviewing a zsh script must report the actual interpreter/version, operating systems tested, commands run, and any unverified cases. Never claim a script passed on macOS because it passed on Linux, or that a plugin is safe because completion works. The tests should fail against a realistic broken implementation, not simply run without assertions.

### Performance

Zsh's high-level expansions can replace many `sed`, `awk`, `basename`, or `cut` subprocesses, but large glob arrays and complex completion functions also carry cost.

**Look for:**

- External command launches inside per-file or per-item loops.
- Repeated filesystem stat/globbing or unbounded recursive traversal.
- Full-file slurping for data that could stream.
- Huge arrays accumulated solely to count or forward items.
- Repeated `compinit`, excessive plugin loading, and expensive prompt hooks.
- Cache invalidation issues and runaway history/completion data.
- Work done during every keypress, prompt redraw, or terminal resize.
- Hidden subprocesses in command substitutions or process substitution.

Prefer measuring first. A shell builtin may be faster for a few strings, but a single external `find` or `awk` command often outperforms thousands of individual zsh operations. Use a representative workload and report elapsed time, startup latency, process count, and output correctness. Use `zsh/zprof` to profile startup functions when appropriate:

```zsh
# Temporary diagnostic only; avoid shipping this in normal ~/.zshrc.
zmodload zsh/zprof
# Load functions/configuration here.
zprof
```

Keep diagnostics out of routine noninteractive startup. Sources: [zsh modules: zprof](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html), [zsh completion](https://zsh.sourceforge.io/Doc/Release/Completion-System.html), repository [performance review standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md).

## Reference Script

### A Complete Script

The example below counts **non-symlink regular `.log` files immediately inside one directory**. It works without GNU-only utilities, handles directory names containing spaces, and returns machine-readable stdout. It intentionally does not recurse, does not follow symlinks, does not modify files, and does not depend on interactive configuration.

Save as `count-logs.zsh`:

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

The example intentionally uses one command per purpose, explicit status and output contracts, a known zsh mode, local variables, and native globbing. A richer version that traverses millions of files should stream work through a suitable external utility rather than building a giant array; a security-sensitive directory traversal also needs an explicit symlink and race policy. Sources: [zsh glob qualifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [zsh functions](https://zsh.sourceforge.io/Doc/Release/Functions.html), [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html).

### Regression Cases

A small shell test can verify the important contract without a framework. Save as `test-count-logs.zsh` alongside the script:

```zsh
#!/usr/bin/env zsh
emulate -R zsh

local_dir=$(mktemp -d) || exit 1
trap 'rm -rf -- "$local_dir"' EXIT

script_dir="${0:A:h}"
script="$script_dir/count-logs.zsh"

# Names with spaces, no-match handling, and nested-file exclusion.
mkdir -p -- "$local_dir/a directory/nested" || exit 1
: > "$local_dir/a directory/first.log" || exit 1
: > "$local_dir/a directory/second file.log" || exit 1
: > "$local_dir/a directory/nested/not-counted.log" || exit 1
: > "$local_dir/a directory/not-counted.txt" || exit 1

actual=$(zsh -f "$script" "$local_dir/a directory") || exit 1
if [[ $actual != 2 ]]; then
  print -ru2 -- "FAIL: expected 2, got $actual"
  exit 1
fi

actual=$(zsh -f "$script" "$local_dir") || exit 1
if [[ $actual != 0 ]]; then
  print -ru2 -- "FAIL: expected 0, got $actual"
  exit 1
fi

# Invalid input must fail with status 2.
if zsh -f "$script" "$local_dir/missing" >/dev/null 2>&1; then
  print -ru2 -- 'FAIL: nonexistent directory unexpectedly succeeded'
  exit 1
else
  rc=$?
  if (( rc != 2 )); then
    print -ru2 -- "FAIL: expected exit 2, got $rc"
    exit 1
  fi
fi

print -r -- 'PASS: count-logs basic regression tests'
```

These tests cover core behavior but **do not** prove every security or portability property. Add tests for symlinks, permission failures, multi-byte names, unexpected shell options, and performance bounds according to the real deployment contract. Do not add tests that depend on the contents of the developer's home directory.

Test status-saving code separately; a syntax-only check cannot catch assignment to a read-only special parameter or an overwritten `pipestatus`. The following can be run in a fresh zsh with `zsh -f ./test-status.zsh`:

```zsh
#!/usr/bin/env zsh
emulate -R zsh

check_exit_code() {
  emulate -L zsh

  if false; then
    return 1
  else
    local rc=$?
    (( rc == 1 )) || return 1
  fi
}

check_pipeline_stages() {
  emulate -L zsh

  false | true
  local -a stages=( "${pipestatus[@]}" )
  (( ${#stages[@]} == 2 && stages[1] == 1 && stages[2] == 0 ))
}

check_exit_code && check_pipeline_stages || exit 1
print -r -- 'PASS: status handling'
```

The first check fails if `rc` is mistakenly renamed to the read-only `status`. The second fails if a command or separate declaration is inserted between the pipeline and the `pipestatus` expansion. Source: [zsh special parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html).

## Review Checklist

### Before Shipping

A reviewer or implementation agent must be able to answer **yes** to the applicable items:

1. **Interpreter:** Does the shebang name zsh correctly? Is the minimum zsh version documented and checked on supported hosts?
2. **Correct language:** Have Bash-specific features and assumptions been removed or deliberately supported? Is emulation used knowingly, not as a migration shortcut?
3. **Scope:** Are executable scripts separate from sourced libraries and interactive startup files? Are option, trap, `cd`, and environment side effects scoped?
4. **Arguments:** Are arguments preserved as distinct strings? Are arrays used instead of concatenated command strings? Is there no unnecessary `eval`?
5. **Expansion:** Are `${...}` flags, word splitting, glob patterns, and regex behavior documented where they matter? Does an unmatched glob do the right thing?
6. **Files:** Are spaces, hyphens, Unicode, newlines, symlinks, and empty directories considered? Are destructive operations narrowly bounded?
7. **Failures:** Are exit statuses inspected at meaningful boundaries? Are `ERR_EXIT`, `PIPE_FAIL`, arithmetic conditions, SIGPIPE, and command substitution behavior understood?
8. **Cleanup:** Do temporary resources have a clear owner and cleanup path across success, failure, and interruption?
9. **Output:** Is stdout parseable? Are warnings/errors sent to stderr? Is log output free of secrets?
10. **macOS/Linux:** Have external utility flags, package presence, path conventions, filesystem behavior, and service environments been tested as promised?
11. **Interactive use:** Do `.zshenv`, `.zprofile`, and `.zshrc` contain only appropriate code? Is `compinit` secure and invoked once? Are prompt/ZLE operations responsive?
12. **Performance:** Are glob arrays, subprocess loops, and startup hooks bounded or measured? Was correctness preserved when optimizing?
13. **Tests:** Does `zsh -n` pass? Do functional tests cover negative/boundary cases and run on the intended operating systems?
14. **Documentation:** Do usage, dependencies, output, side effects, and recovery instructions match actual behavior?
15. **Review discipline:** Are claimed tests and measurements real? Are warnings ranked by actual risk rather than stylistic preference?

The [repository-wide review standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md) governs severity, evidence, regression analysis, architecture, and the final audit format. A long script is not automatically wrong; an undocumented state mutation, brittle parser, or unhandled failure is.

## Primary References

Prefer authoritative manuals over copied configuration fragments. Relevant references include:

- **zsh project:** [Z Shell Manual](https://zsh.sourceforge.io/Doc/Release/) (5.9.2, July 2026), [Invocation](https://zsh.sourceforge.io/Doc/Release/Invocation.html), [Startup Files](https://zsh.sourceforge.io/Doc/Release/Files.html), [Shell Grammar](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html), [Expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html), [Parameters](https://zsh.sourceforge.io/Doc/Release/Parameters.html), [Options](https://zsh.sourceforge.io/Doc/Release/Options.html), [Builtin Commands](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html), [Functions](https://zsh.sourceforge.io/Doc/Release/Functions.html).
- **zsh advanced features:** [Conditional Expressions](https://zsh.sourceforge.io/Doc/Release/Conditional-Expressions.html), [Arithmetic Evaluation](https://zsh.sourceforge.io/Doc/Release/Arithmetic-Evaluation.html), [Redirection](https://zsh.sourceforge.io/Doc/Release/Redirection.html), [Prompt Expansion](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html), [Zsh Line Editor](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html), [Completion System](https://zsh.sourceforge.io/Doc/Release/Completion-System.html), [Zsh Modules](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html), [User's Guide](https://zsh.sourceforge.io/Guide/), [Release Notes](https://zsh.sourceforge.io/releases.html).
- **Scripting OS X:** [Moving to zsh](https://scriptingosx.com/2019/06/moving-to-zsh/), [Configuration Files](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/), [Shell Options](https://scriptingosx.com/2019/06/moving-to-zsh-part-3-shell-options/), [Aliases and Functions](https://scriptingosx.com/2019/07/moving-to-zsh-part-4-aliases-and-functions/), [Completions](https://scriptingosx.com/2019/07/moving-to-zsh-part-5-completions/), [Prompt Customization](https://scriptingosx.com/2019/07/moving-to-zsh-06-customizing-the-zsh-prompt/), [Scripting zsh](https://scriptingosx.com/2019/08/moving-to-zsh-part-8-scripting-zsh/), [Associative Arrays](https://scriptingosx.com/2019/11/associative-arrays-in-zsh/), [On the Shebang](https://scriptingosx.com/2017/10/on-the-shebang/).
- **ArchWiki:** [Zsh](https://wiki.archlinux.org/title/Zsh) and [Command-line shell](https://wiki.archlinux.org/title/Command-line_shell), including distribution startup conventions, packaging, completion, and history setup. Arch-specific instructions should not be mistaken for universal zsh defaults.
- **Apple:** [Change the default shell](https://support.apple.com/guide/terminal/change-the-default-shell-trml113/mac), [Writing custom build scripts](https://developer.apple.com/documentation/xcode/writing-custom-build-scripts), [Homebrew installation guidance](https://docs.brew.sh/Installation) for common user-installed zsh/tool paths.
- **POSIX and GNU:** [POSIX shell and utilities](https://pubs.opengroup.org/onlinepubs/9799919799/), [GNU Bash manual](https://www.gnu.org/software/bash/manual/bash.html) for comparison, [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/), [GNU Findutils](https://www.gnu.org/software/findutils/manual/html_mono/find.html).
- **Style and testing:** [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html), [ShellCheck's zsh limitation](https://www.shellcheck.net/wiki/SC1071), [Scripting OS X: ShellCheck and zsh](https://scriptingosx.com/2019/08/shellcheck-and-zsh/), [repository code-review standard](https://github.com/estyseesghosts/style-guides/blob/master/README.md), and the repository [Bash guide](https://github.com/estyseesghosts/style-guides/blob/master/bash-style-guide.md).

## When in Doubt: Be Consistent

Follow the existing project's conventions when they are safe, readable, and compatible with its supported shell. A local convention is a useful tie-breaker, not a reason to preserve a genuine bug.

Use zsh's features where they make the code more reliable and explicit: arrays for argument lists, local option scopes for functions, appropriate glob qualifiers for bounded file selection, and native completion only in interactive configuration. Do not add an advanced feature simply because zsh provides it.

**Final rule:** Prefer understandable code with an explicit contract, predictable errors, and tests proving behavior. A readable loop with correct quoting and status handling is better than a clever expansion whose assumptions nobody can safely maintain.
