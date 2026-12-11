# Jujutsu (`jj`) for Coding Agents: A Complete Field Guide

> **Scope and version.** This guide targets **jj 0.48.0** (released 3 December 2026). jj is still pre-1.0
> and ships breaking changes almost every month. Before relying on any flag in this guide, run
> `jj --version`. When the guide and `jj help <command>` disagree, **`jj help` wins**.
>
> **Audience.** AI coding agents (and the people configuring them) working in a repository where `jj`
> is the version control tool, usually on top of a Git repo.

---

## Table of contents

1. [The 20 rules (read this if nothing else)](#1-the-20-rules-read-this-if-nothing-else)
2. [The mental model: how jj actually works](#2-the-mental-model-how-jj-actually-works)
3. [Setting up for non-interactive, scripted use](#3-setting-up-for-non-interactive-scripted-use)
4. [Revsets and filesets: how to name commits and files](#4-revsets-and-filesets-how-to-name-commits-and-files)
5. [Reading state (safe, read-only commands)](#5-reading-state-safe-read-only-commands)
6. [Making and shaping changes](#6-making-and-shaping-changes)
7. [Bookmarks, remotes, fetching and pushing](#7-bookmarks-remotes-fetching-and-pushing)
8. [Conflicts](#8-conflicts)
9. [Undo, the operation log, and recovery](#9-undo-the-operation-log-and-recovery)
10. [Workspaces, concurrency, and multiple agents](#10-workspaces-concurrency-and-multiple-agents)
11. [Git interoperability (colocated repos)](#11-git-interoperability-colocated-repos)
12. [What jj does NOT do](#12-what-jj-does-not-do)
13. [Things agents must avoid](#13-things-agents-must-avoid)
14. [Recipes for common agent tasks](#14-recipes-for-common-agent-tasks)
15. [Full command reference](#15-full-command-reference)
16. [Renamed and removed commands (for reading old docs)](#16-renamed-and-removed-commands-for-reading-old-docs)
17. [Checklists](#17-checklists)

---

## 1. The 20 rules (read this if nothing else)

1. **Your files are already in a commit.** jj has no staging area and no "uncommitted changes". The
   working copy *is* a commit, called `@`, and almost every `jj` command records ("snapshots") the
   current files into it first.
2. **Every new file is tracked automatically** unless `.gitignore` excludes it. Never leave scratch
   files, logs, build output, `.env` files or secrets in the working tree. Check `jj status` before
   anything leaves the machine.
3. **Always pass `-m "message"`** to `describe`, `commit`, `new`, `squash` and `split`. Without it,
   jj may open a text editor, and your process will hang.
4. **Never use interactive modes**: `-i`, `--interactive`, `--tool`, `jj diffedit`, `jj arrange`, a bare
   `jj split` (no paths), `jj resolve` without `--tool :ours`/`:theirs`, `jj config edit`, `jj file edit`.
5. **Use change IDs, not commit IDs**, to refer to your work. Change IDs (letters `k`–`z`, e.g. `kntqzsqt`)
   stay the same when a commit is rewritten. Commit IDs (hex) change on every rewrite.
6. **Start each new unit of work with `jj new`** (or `jj new -m "..."`). Otherwise, your edits get mixed
   into whatever change `@` currently is.
7. **Bookmarks (jj's branches) do not advance by themselves** when you create new commits. Move them
   explicitly with `jj bookmark set`, `jj bookmark move` or `jj bookmark advance`.
8. **The commit to push is usually `@-`, not `@`.** After `jj commit`, `@` is a new empty commit.
9. **Rewriting history is normal and safe locally.** Descendants are rebased automatically. Immutable
   commits (trunk, tags, untracked remote bookmarks) are protected. **Never pass `--ignore-immutable`**
   unless a human has asked you to.
10. **Conflicts don't stop commands.** A rebase that conflicts still "succeeds" and stores the conflict
    in the commit. Always check `jj status` / `jj log -r 'conflicts()'` after rebases, fetches and squashes.
11. **Use `--git` for diffs you need to parse.** The default diff format is word-level color output,
    not a patch.
12. **Use templates (`-T`) and `--no-graph` for machine-readable output.** Do not scrape the default
    human output.
13. **Disable the pager and colors**: `--no-pager --color=never`, or set `ui.paginate=never`.
14. **`jj undo` is your safety net**, but it only affects the local repository. It cannot un-push.
15. **Preview pushes with `jj git push --dry-run`**, and push named bookmarks explicitly (`-b name`).
    Pushing is outward-facing: get human approval where your instructions require it.
16. **Don't run Git write commands in a colocated repo** (`git commit`, `git checkout`, `git rebase`,
    `git reset`, `git stash`, `git merge`, `git pull`). Read-only Git commands are fine.
17. **Git hooks do not run.** Run formatters, linters and tests yourself (or via `jj fix` / `jj run`).
18. **Destructive defaults exist**: a bare `jj restore` discards all changes in `@`. `jj abandon` deletes
    bookmarks that point at abandoned commits. `jj workspace remove` deletes a directory.
19. **One agent per workspace.** Parallel agents each get their own `jj workspace add` directory and
    must never rewrite each other's commits.
20. **After any non-trivial command, verify** with `jj st`, `jj log`, and `jj op show -p` (what the last
    operation changed).

---

## 2. The mental model: how jj actually works

### 2.1 The working copy is a commit

In Git, your files are in three places: the working tree, the index (staging area), and `HEAD`. In jj
there is only the commit graph. The directory you edit is the materialization of one commit, the
**working-copy commit**, written `@`.

Most `jj` commands follow a three-step process:

1. **Snapshot**: scan the working directory and rewrite `@` so it matches the files on disk. New files
   are added (if not ignored), deleted files are removed, modified files are updated.
2. **Do the operation**: describe, rebase, squash, whatever you asked for.
3. **Update the working copy**: if the operation changed what `@` should contain (e.g. you moved to
   another commit or rebased `@`), rewrite the files on disk to match.

Consequences:

- There is no `git add`. There is no "unstaged" or "untracked but not ignored" state for new files under
  the default config.
- Saving a file does nothing by itself. The snapshot happens the **next time you run a `jj` command**
  (even `jj status` or `jj log`). `jj util snapshot` forces one explicitly.
- `@` is usually "work in progress". When it is empty and has no description, that's the normal
  "clean" state: `(empty) (no description set)`.
- When you move away from an empty, undescribed working-copy commit (e.g. `jj edit X` or `jj new X`
  where `X` is not a descendant of `@`), jj discards it automatically. You don't need to clean those up.

### 2.2 Change IDs vs. commit IDs

Every commit has two identifiers:

| | Change ID | Commit ID |
|---|---|---|
| Looks like | `kntqzsqt` (letters `k`–`z` only) | `3f9a1c0e` (hex) |
| Stable across rewrites? | **Yes**. Amending, rebasing or rewording keeps it | **No**. Any rewrite produces a new one |
| Identifies | "this logical change" | "this exact snapshot" |
| Use it for | Everything you do during a task | Pinning an exact old version (e.g. from `jj evolog` or `jj op log`) |

Both can be abbreviated to any unique prefix. `jj log` highlights the shortest unique prefix. In
scripts, prefer a longer prefix (e.g. `change_id.short(12)`) so it stays unique as the repo grows.

Because the letters `k`–`z` never overlap with hex digits, a short ID is never ambiguous between the
two kinds.

### 2.3 Rewriting is the normal workflow

In jj you constantly rewrite commits: amend, reword, split, squash, reorder. Whenever a commit is
rewritten, **all its descendants are automatically rebased** onto the new version. There is no
`--continue`, no "rebase in progress" state, and no detached-HEAD drama.

The old versions don't disappear. They become **hidden** and stay reachable through the operation log
and `jj evolog`.

### 2.4 Immutable commits

Some commits are protected from rewriting. By default, `immutable_heads()` is:

```
trunk() | tags() | untracked_remote_bookmarks() | untracked_remote_tags()
```

These commits and all their ancestors are immutable. So is the root commit, always. Any command that
would rewrite them fails with an error. Note what this means:

- `main@origin` (trunk) and everything under it is protected.
- Your own pushed PR branch is a **tracked** remote bookmark, so it is **not** immutable. You can (and
  normally do) rewrite and force-push PR branches.
- `--ignore-immutable` bypasses the protection for one command. Don't use it on your own initiative.

Revsets `mutable()` and `immutable()` show which is which.

### 2.5 Bookmarks are named pointers, and there is no "current branch"

A **bookmark** is jj's equivalent of a Git branch: a name pointing at a commit. Key differences from Git:

- There is no checked-out/current bookmark. `@` is never "on" a bookmark.
- Creating a new commit on top of a bookmarked commit does **not** move the bookmark.
- When the commit a bookmark points to is **rewritten**, the bookmark **follows** to the new version.
- When the commit is **abandoned**, the bookmark is deleted (unless you pass `--retain-bookmarks`).
- Remote bookmarks are written `name@remote` (e.g. `main@origin`). A local bookmark can **track** a
  remote bookmark, which links them for push and fetch.
- A bookmark can become **conflicted** (pointing at several commits at once) after concurrent updates.
  It shows as `name??` in `jj log`.

You often don't need bookmarks at all until it's time to push. Anonymous chains of commits are
completely normal in jj.

### 2.6 Conflicts are first-class

When a rebase or merge produces a conflict, jj does not stop. It records the conflict **inside the
commit** (as a structured representation of the sides, not as text markers) and carries on. Conflicted
commits can be rebased, merged and edited like any others. You resolve them whenever you choose,
usually by editing the files in a working copy on top of the conflicted commit. See [section 8](#8-conflicts).

### 2.7 The operation log

Every command that modifies the repository records an **operation**: a snapshot of the whole repo view
(all visible heads, bookmarks, tags, and each workspace's `@`). That gives you:

- `jj op log`: the history of everything you did.
- `jj undo` / `jj redo`: step backwards and forwards through operations, like an editor's undo stack.
- `jj op restore <op>`: put the whole repo back to how it was at any past operation.
- `jj --at-op <op> <command>`: look at the repo as it was at a past operation, without changing anything.

This is the main reason jj is safe for agents to experiment with locally.

### 2.8 Divergence

Two situations involve the word "divergent":

- **Divergent operations**: two jj processes modified the repo at the same time. jj detects multiple
  operation-log heads and merges them automatically on the next command (a 3-way merge of the views).
  Conflicting results (e.g. a bookmark moved two different ways) are recorded as conflicts.
- **Divergent changes**: two *visible* commits share the same change ID. This happens when the same
  change is rewritten in two places, e.g. by two workspaces or after a concurrent operation. `jj log`
  marks them as divergent, and a change ID alone no longer identifies one commit. Use commit IDs to
  tell them apart, and resolve with `jj converge` or by abandoning the unwanted copy.

### 2.9 The root commit

Every repo has a virtual root commit, `root()`, with change ID `zzzzzzzz` and commit ID `00000000`. It is
empty and immutable. All other commits descend from it.

### 2.10 Storage and colocation

jj stores commits in a Git object store, so a jj repo is also a Git repo. In a **colocated** repo (the
default for `jj git init` and `jj git clone`), `.jj/` and `.git/` sit side by side in the same working
directory, and jj keeps Git's refs and `HEAD` in sync automatically. Git tooling (IDEs, `gh`, CI scripts)
keeps working. Git will usually show a **detached HEAD**; that is expected. See [section 11](#11-git-interoperability-colocated-repos).

---

## 3. Setting up for non-interactive, scripted use

Agents run without a terminal UI. The main risks are an editor opening and waiting forever, a pager
waiting for keypresses, and color codes polluting parsed output.

### 3.1 Environment and flags

```bash
# Never hang in a pager
export JJ_PAGER=cat              # or pass --no-pager on every command
# Identity used for new commits (ask the user; don't invent one)
export JJ_USER="Agent Name"
export JJ_EMAIL="agent@example.com"
```

Global flags useful on every call:

| Flag | Effect |
|---|---|
| `--no-pager` | Disable the pager for this command |
| `--color=never` | No ANSI escapes |
| `--quiet` | Hide non-primary output (snapshot and rebase notices, progress bars). Warnings and errors still print. Don't use it if you want to see what was rebased. |
| `--config NAME=VALUE` | One-off config override, e.g. `--config ui.paginate=never` |
| `-R PATH` / `--repository PATH` | Operate on a repo other than the one containing the current directory |

The editor is chosen in this order: `$JJ_EDITOR` > `ui.editor` > `$VISUAL` > `$EDITOR`. The default is
nano. As a **safety net** (not a substitute for `-m`), you can set:

```bash
export JJ_EDITOR=true   # "editor" that exits immediately without changing the file
```

With this, a command that unexpectedly opens an editor returns immediately and keeps the pre-filled
text (lines starting with `JJ:` are stripped). That is better than hanging, but it may leave a
description you didn't intend, so still pass `-m` everywhere.

**Do not change the user's jj config** (`jj config set --user ...`) unless asked. Prefer environment
variables or `--config` flags scoped to your own commands.

### 3.2 Things that can still prompt

- `jj git push` when the user enabled `git.confirm-before-push` (new in 0.48). That is a human checkpoint.
  Don't override it with `--config`.
- Signing (`jj sign`, `revsets.git-sign-on-push`) may invoke GPG/SSH agents that prompt for a passphrase.
- `jj converge` prompts by default. Use `--no-interactive`.
- `jj next` / `jj prev` prompt when the target is ambiguous (several children). Use `jj new X` or
  `jj edit X` with an explicit revision instead.
- A stale working copy may prompt you to run `jj workspace update-stale` (unless
  `snapshot.auto-update-stale = true`).
- Any `-i`/`--tool`/diff-editor/merge-editor path opens a full-screen TUI.

### 3.3 Checking the environment before you start

```bash
jj --version                 # know which docs apply
jj root                      # confirm you're in a jj repo, and where its root is
jj st --no-pager             # what's in @ right now, any conflicts
jj log --no-pager -n 15      # where you are in the graph
jj config list user          # identity (read-only)
jj git remote list           # remotes
```

If `jj root` fails but `.git` exists, the repo isn't initialized for jj. Don't run `jj git init` without
the user's go-ahead: it creates `.jj/` and changes how their repo behaves.

---

## 4. Revsets and filesets: how to name commits and files

### 4.1 Revsets (commit selection)

Almost every `-r`, `-o`, `--from`, `--into` and positional revision argument is a **revset expression**.
**Always single-quote revsets in the shell** (they contain `|`, `&`, `~`, `(`, `)`, `:`).

**Symbols**

| Expression | Meaning |
|---|---|
| `@` | The working-copy commit in this workspace |
| `other_ws@` | `@` of another workspace named `other_ws` |
| `kntqz` | A change ID prefix |
| `3f9a1c` | A commit ID prefix |
| `main` | Local bookmark `main` |
| `main@origin` | Remote bookmark `main` on remote `origin` |
| `v1.2.0` | A tag |
| `root()` | The root commit |

**Operators**

| Expression | Meaning |
|---|---|
| `x-` | Parents of `x` (`@-` = parent of working copy; `@--` = grandparent) |
| `x+` | Children of `x` |
| `::x` | `x` and all its ancestors |
| `x::` | `x` and all its descendants |
| `x::y` | Commits that are descendants of `x` and ancestors of `y` (the path between, inclusive) |
| `x..y` | Ancestors of `y` that are not ancestors of `x` (like Git's `x..y`) |
| `..x` | Ancestors of `x`, excluding the root |
| `x \| y` | Union |
| `x & y` | Intersection |
| `x ~ y` | Difference (`x` but not `y`) |
| `~x` | Everything not in `x` |

**Useful functions** (check `jj help -k revsets` for the full list in your version)

| Function | Meaning |
|---|---|
| `all()` | All visible commits |
| `trunk()` | Head of the default remote branch (`main`/`master`/`trunk` on `origin` or `upstream`); `root()` if none |
| `mine()` | Commits authored by the configured user |
| `mutable()` / `immutable()` | Rewritable or protected commits |
| `bookmarks([pattern])` / `remote_bookmarks([pattern])` / `tags([pattern])` | Commits with those refs |
| `heads(x)` / `roots(x)` | Commits in `x` with no descendants / no ancestors in `x` |
| `conflicts()` | Commits containing unresolved conflicts |
| `empty()` | Commits with no file changes (note: includes merge commits that add nothing) |
| `merges()` | Commits with more than one parent |
| `description(pattern)` | Match commit messages |
| `author(pattern)` / `committer(pattern)` | Match people |
| `files(fileset)` | Commits touching the given paths |
| `latest(x, n)` | The `n` most recent commits in `x` |
| `present(x)` | `x`, or nothing if `x` doesn't exist (instead of an error) |
| `visible_heads()` | All visible heads |

String patterns inside functions accept prefixes such as `exact:`, `glob:`, `regex:`, `substring:`.
Defaults vary per function, so check `jj help -k revsets`.

**Examples**

```bash
jj log -r '::@ & mutable()'                 # my unpushed/rewritable stack under @
jj log -r 'trunk()..@'                      # what @ has that trunk doesn't
jj log -r 'mine() & ~::trunk()'             # all my work not yet merged
jj log -r 'conflicts()'                     # anything conflicted
jj log -r 'empty() & mutable() & ~merges() & ~@'   # stray empty commits
jj log -r 'description(substring:"WIP")'
jj log -r 'files("src/parser.rs")'          # commits touching a file
```

**Gotchas**

- A revision argument that must resolve to **one** commit fails if the revset yields several
  (e.g. a conflicted bookmark `main??`, or `@-` on a merge commit).
- Some commands deliberately accept multiple revisions (`describe`, `abandon`, `rebase -r`, `log`).
  An expression like `'@::'` may then match more commits than you meant. Preview with
  `jj log -r '<expr>'` before using an expression in a rewriting command.

### 4.2 Filesets (path selection)

Path arguments (`jj diff src/`, `jj squash foo.rs`, `jj restore tests/`) are **fileset** expressions.

| Expression | Meaning |
|---|---|
| `src/lib.rs` | That file, or everything under that directory (cwd-relative) |
| `'glob:**/*.rs'` | Glob, cwd-relative |
| `'root:src/lib.rs'` | Path relative to the repo root, regardless of cwd |
| `'file:"Makefile"'` | Exactly that file (not a directory prefix) |
| `'src ~ src/generated'` | Difference |
| `'a \| b'`, `'a & b'`, `'~a'` | Union / intersection / complement |

**Gotcha:** filenames containing spaces or operator characters (`(`, `)`, `~`, `|`, `&`, `:`) must be
quoted *inside* the fileset, e.g. `jj diff '"weird (copy).txt"'`.

Paths are cwd-relative. Run jj from the repo root or use `root:` to avoid surprises.

---

## 5. Reading state (safe, read-only commands)

Read-only commands never change commits, but **they still snapshot the working copy**. That is
normally what you want: it records your edits. The global `--ignore-working-copy` skips the snapshot
(useful for prompts and status bars). Agents generally shouldn't use it when making decisions, because
the answer can be stale.

### 5.1 `jj status` (alias `jj st`)

Shows the files changed in `@` relative to its parent(s), the working-copy and parent commits,
unresolved conflicts in `@`, and conflicted bookmarks. This should be your first and last command in
every task.

### 5.2 `jj log`

Shows a graph of commits. With no `-r`, it uses `revsets.log`, which defaults to
`present(@) | ancestors(immutable_heads().., 2) | trunk()`: your mutable work, a little context, and
trunk. **It doesn't show everything.** Use `-r 'all()'` or a specific revset when you need more.

| Option | Effect |
|---|---|
| `-r REVSET` | Which commits to show (repeatable) |
| `-n N` / `--limit N` | Show at most N commits |
| `--no-graph` | Plain list, no ASCII graph (good for parsing) |
| `-T TEMPLATE` | Custom output template |
| `-p` / `--patch`, `-s` / `--summary`, `--stat`, `--git` | Include diffs |
| `--reversed` | Oldest first |
| `PATHS...` | Only commits touching these paths |

**Machine-readable output via templates:**

```bash
jj log --no-graph --color=never -r '::@ & mutable()' \
  -T 'change_id.short(12) ++ "\t" ++ commit_id.short(12) ++ "\t" ++ if(empty, "empty", "nonempty") ++ "\t" ++ if(conflict, "conflict", "ok") ++ "\t" ++ description.first_line() ++ "\n"'
```

Handy template keywords: `change_id`, `commit_id`, `description`, `author`, `committer`, `bookmarks`,
`local_bookmarks`, `remote_bookmarks`, `tags`, `empty`, `conflict`, `divergent`, `immutable`,
`current_working_copy`, `parents`. Recent versions also have a `json(...)` template function for
structured output. Confirm with `jj help -k templates` before depending on it.

### 5.3 `jj show [REV]`

Description plus full diff of one revision (default `@`). Use `--git` for a patch, `-s` for a file
summary, `--stat` for stats. Accepts multiple revisions.

### 5.4 `jj diff`

| Usage | Meaning |
|---|---|
| `jj diff` | Changes in `@` vs. its parent(s): what you've done in the current change |
| `jj diff -r X` | Changes introduced by `X` (vs. its parents) |
| `jj diff --from A --to B` | Difference between two snapshots |
| `jj diff --from trunk()` | Everything from trunk up to `@` |
| `jj diff PATHS` | Restrict to paths |

Output formats: `--git` (unified patch, **use this for parsing**), `-s`/`--summary` (status letters per
file), `--stat`, `--name-only`, `--color-words` (the default human format). Default format is controlled
by `ui.diff-formatter` (default `:color-words`).

### 5.5 Other read-only commands

| Command | Purpose |
|---|---|
| `jj evolog -r X` | History of change `X`: each earlier commit ID it had (recent versions also show the operation that produced it). `-p` shows how it changed each time. |
| `jj interdiff --from A --to B` | Compare the *diffs* of two revisions, e.g. "what changed in my PR between review rounds" |
| `jj file show -r X PATH` | Print a file's contents at revision `X` |
| `jj file list -r X` | List files at revision `X` |
| `jj file annotate PATH` | Blame: which change last touched each line |
| `jj file search ...` | Search file contents in a revision (syntax changed recently; see `jj file search --help`) |
| `jj bookmark list` (`-a` for all remotes) | Bookmarks and their targets, tracking state, conflicts |
| `jj tag list` | Tags |
| `jj op log` | Operation history (`-n`, `--op-diff`, `-p`) |
| `jj op show [OP] -p` | What one operation changed (default: the latest). Great for verifying your last command. |
| `jj op diff --from OP1 --to OP2` | Repo-level difference between two operations |
| `jj workspace list` | Workspaces and where they are |
| `jj root` | Workspace root directory |
| `jj git remote list` | Remotes |
| `jj config list [NAME]` / `jj config get NAME` | Effective configuration |
| `jj help -k <keyword>` | Built-in docs: `revsets`, `filesets`, `templates`, `bookmarks`, `config`, `tutorial`, ... |

---

## 6. Making and shaping changes

### 6.1 The two basic workflows

**A. "Describe first, then work" (recommended for agents)**

```bash
jj new -m "parser: handle trailing commas"   # new empty change on top of @, with a message
# ... edit files ...
jj st                                         # snapshot + review
jj new -m "parser: add tests for trailing commas"
# ... edit files ...
jj new                                        # leave an empty @ on top when done
```

**B. "Work, then commit"**

```bash
# ... edit files in @ ...
jj commit -m "parser: handle trailing commas"   # = describe @ + new empty @ on top
```

Both produce the same shape: your finished change(s) at `@-` and below, plus an empty `@` on top.

### 6.2 `jj new`: create a new change

`jj new [REVSETS]` creates a new **empty** change and (by default) makes it the working copy.

| Usage | Result |
|---|---|
| `jj new` | New change on top of `@` |
| `jj new X` | New change on top of `X` (start work somewhere else) |
| `jj new trunk()` | Start fresh from trunk |
| `jj new A B` | **Merge commit** with parents `A` and `B` |
| `jj new -m MSG` | Set its description |
| `jj new --no-edit X` | Create it but keep `@` where it is |
| `jj new -A X` (`--insert-after`) | Insert after `X`: `X`'s children are rebased onto the new change |
| `jj new -B X` (`--insert-before`) | Insert between `X` and its parents: `X` is rebased onto it |

What it does **not** do: it doesn't move bookmarks, doesn't commit anything "pending" (everything is
already in `@`), and doesn't discard `@`'s content (the old `@` simply becomes the parent).

### 6.3 `jj describe` (alias `desc`): set the message

```bash
jj describe -m "fix: handle empty input"          # @
jj describe -r kntqz -m "refactor: extract helper"  # any mutable revision
jj describe kntqz mlpqr -m "WIP"                  # same message on several revisions
printf 'title\n\nbody\n' | jj describe --stdin    # multi-line messages
```

Without `-m`/`--stdin` it **opens an editor**. Rewording rewrites the commit (new commit ID, same change
ID) and rebases descendants.

### 6.4 `jj commit` (alias `ci`)

- `jj commit -m MSG`: equivalent to `jj describe -m MSG` followed by `jj new`.
- `jj commit -m MSG PATHS...`: keep only those paths in the current change, and move everything else
  into the new working-copy commit on top. It's a quick "commit only these files" split.
- Always acts on `@`. Has no `-r`.
- Does **not** move bookmarks forward.
- Without `-m`, opens an editor.

### 6.5 `jj edit`: make an existing commit the working copy

`jj edit X` checks out `X` *itself* as `@`. Any file edits now **amend `X` directly**, and `X`'s
descendants are rebased on every snapshot.

This is powerful but easy to misuse: it's easy to forget you're inside an older commit and keep piling
unrelated edits into it. Prefer **`jj new X` + edit + `jj squash`** (section 6.6) when you want to amend
a commit. It lets you review the fix-up (`jj diff`) before folding it in. Fails on immutable commits.

### 6.6 `jj squash`: move changes into another commit

Moves changes from one revision into another. **Default: all of `@` into its parent `@-`.**

| Usage | Effect |
|---|---|
| `jj squash` | Fold all of `@` into `@-` |
| `jj squash PATHS` | Fold only those paths |
| `jj squash -r X` | Fold `X` into its parent (fails for merge commits) |
| `jj squash --into X` (`-t`) | Move `@`'s changes into `X` (any mutable revision, not just the parent) |
| `jj squash --from A --into B` (`-f`, `-t`) | Move `A`'s changes into `B` |
| `jj squash -m MSG` | Set the combined description |
| `jj squash -u` (`--use-destination-message`) | Keep the destination's message, drop the source's |
| `jj squash -k` (`--keep-emptied`) | Don't abandon the source if it becomes empty |

**Editor behavior:** when the source is fully emptied (so it gets abandoned) and **both** source and
destination have non-empty descriptions, jj opens an editor to combine them. **Always pass `-m` or `-u`**
to avoid that.

When the source is `@` and gets abandoned, a new empty `@` replaces it automatically.

Experimental: `-o/-A/-B` create a *new* commit from the squashed changes instead of squashing into an
existing one.

### 6.7 `jj split`: split one commit into two

`jj split [-r X] PATHS... -m MSG`

- The changes matching `PATHS` stay in the original commit (which gets the `-m` message). The rest
  goes into a new child commit, which keeps the original description.
- `-p`/`--parallel`: make the two parts siblings instead of parent and child.
- `-o/-A/-B`: put the selected changes into a new commit elsewhere.
- Bookmarks pointing at the original move forward to the second commit.
- **With no paths, `split` is interactive** (opens a diff editor TUI). Never run it without paths.
  Splitting individual *hunks* within one file has no non-interactive form. Instead, restructure with
  `jj new` + edits + `jj squash PATHS`, or write the two versions of the file yourself.
- Splitting an empty commit isn't supported.

### 6.8 `jj absorb`: auto-distribute fix-ups into the stack

`jj absorb [PATHS]` takes the changes in `@` (or `--from X`) and moves each hunk into the **closest
mutable ancestor that last modified those lines**. Hunks with no unambiguous destination stay in the
source. The source is abandoned only if everything was absorbed and it has no description.

Ideal for "I fixed review comments across a stack of 4 commits". Always check the result with
`jj op show -p` or `jj log -p`. `-t/--into` limits candidate destinations (default `mutable()`).
Don't use `-i`/`--tool`.

### 6.9 `jj restore`: copy file contents from another revision

Copies paths from a source revision into a destination so the destination's content matches.

| Usage | Effect |
|---|---|
| `jj restore PATHS` | Discard changes to `PATHS` in `@` (restore from parent) |
| `jj restore` | ⚠️ **Discard ALL changes in `@`**. `@` becomes empty but keeps its description. |
| `jj restore --from X PATHS` | Make `PATHS` in `@` match revision `X` |
| `jj restore --from X --into Y PATHS` | Make `PATHS` in `Y` match `X` |
| `jj restore -c X PATHS` (`--changes-in`) | Undo the changes revision `X` made to `PATHS` (rewrites `X`) |
| `--restore-descendants` | Keep descendants' *content* unchanged instead of rebasing their diffs |

Discarded content is recoverable through `jj undo` / `jj evolog`. Still, never run a bare `jj restore`
casually.

### 6.10 `jj abandon`: drop commits

`jj abandon [REVSETS]` (default `@`): removes the revisions from the visible graph. Their descendants
are rebased onto the abandoned commits' parents, so **the changes those commits introduced disappear
from descendants too**.

- Bookmarks pointing to abandoned commits are **deleted** unless `--retain-bookmarks` (which moves them to the parent).
- `--restore-descendants` keeps the descendants' file contents unchanged.
- Abandoning `@` gives you a fresh empty `@`.
- Abandoned commits are hidden, not destroyed. `jj undo` brings them back.

### 6.11 `jj rebase`: move commits

Preserves each commit's *diff* while changing its parents. Default with no selection flag: `-b @`.

**Which commits move**

| Flag | Moves |
|---|---|
| `-b X` (`--branch`) | The whole branch containing `X`: everything in `roots(dest..X)::`, i.e. `X`, its ancestors not already in the destination, and all their descendants |
| `-s X` (`--source`) | `X` and all its descendants |
| `-r X` (`--revisions`) | Only `X`. Its descendants are rebased onto `X`'s old parent(s) to close the gap. |

**Where they go**

| Flag | Placement |
|---|---|
| `-o D` (`--onto`) | Selected commits become children of `D`. `D`'s existing children are unaffected. Repeat for a merge. |
| `-A D` (`--insert-after`) | Inserted after `D`; `D`'s existing children are rebased onto the moved commits |
| `-B D` (`--insert-before`) | Inserted between `D` and its parents |

Extra: `--skip-emptied` abandons commits that become empty. `--simplify-parents` removes redundant parents.

Examples:

```bash
jj rebase -b @ -o 'trunk()'        # move my whole stack onto latest trunk
jj rebase -s kntqz -o mlpqr        # move kntqz and descendants onto mlpqr
jj rebase -r kntqz -B mlpqr        # move one commit to just before mlpqr (reorder)
jj rebase -r kntqz -o @-           # pull one commit out and put it under @
```

Older docs show `-d/--destination`. Current docs list only `-o/--onto`. Use `-o`.

Rebasing **never stops for conflicts**. Check `jj log -r 'conflicts()'` afterwards.

### 6.12 Other shaping commands

| Command | What it does | Notes |
|---|---|---|
| `jj duplicate X [-o D \| -A D \| -B D]` | Copy commits (new change IDs) | Like cherry-pick. Without a destination, duplicates onto the same parents. |
| `jj revert -r X -o D` | New commit(s) applying the inverse of `X`, placed at `-o/-A/-B` | A destination flag is required |
| `jj parallelize X::Y` | Make a linear chain of commits into siblings | |
| `jj simplify-parents -r X` | Remove parents that are ancestors of other parents | |
| `jj metaedit -r X ...` | Change metadata only: `-m`, `--update-author`, `--author "Name <email>"`, `--author-timestamp`, `--update-change-id`, `--force-rewrite` | Don't rewrite authorship of other people's commits without being asked |
| `jj file chmod x\|n PATHS -r X` | Set/clear the executable bit | |
| `jj file track PATHS` / `jj file untrack PATHS` | Start/stop tracking | `untrack` only sticks if the path is also ignored (or excluded from `snapshot.auto-track`); otherwise it's re-tracked on the next snapshot |
| `jj file delete` | Remove files from a given revision (0.46+) | Check `--help` for flags |
| `jj fix [-s X]` | Run configured formatters (`fix.tools.*`) over mutable revisions, rewriting each commit | Needs config; does nothing useful without it |
| `jj run -r REVSET -- CMD` | Run a command in an isolated working copy per revision, amend each revision with the result, rebase descendants | See 6.13 |
| `jj sign` / `jj unsign` | Add/drop cryptographic signatures | May prompt for a passphrase |
| `jj sparse set/list/reset/edit` | Control which paths are materialized on disk | `edit` opens an editor |
| `jj bisect run ...` | Automated bisection with a test command | Check `jj bisect run --help` for the range flags in your version |

### 6.13 `jj run`: per-commit commands (0.43+)

`jj run` checks out each selected revision into its own private working copy, runs a command there, and
amends the revision with whatever the command changed. Descendants are then rebased so the change
propagates.

```bash
jj run -r 'trunk()..@' -- cargo fmt              # format every commit in my stack
jj run -r 'trunk()..@' --ignore-changes -- cargo test   # test each commit, change nothing
jj run -j 4 -r 'trunk()..@' --ignore-changes -- make check
```

| Option | Effect |
|---|---|
| `--ignore-changes` | Run read-only (tests, lints). Discards changes. Works on immutable commits. |
| `-j N` | Parallel jobs (default from `run.jobs`, 1) |
| `--ignore-errors` | Keep going after failures (successful changes are still applied) |
| `--keep-changes` | Keep a failed command's changes |
| `--restore-descendants` | Don't propagate diffs to descendants |
| `--clean` | Fresh checkout per revision (default reuses working copies/build artifacts) |
| `--root` | Run from the workspace root |

The command sees `JJ_CHANGE_ID`, `JJ_COMMIT_ID`, `JJ_WORKSPACE_ROOT`. Without `--ignore-changes`,
`jj run` **rewrites every selected commit**. Make sure that's what you want.

---

## 7. Bookmarks, remotes, fetching and pushing

### 7.1 Bookmark commands

| Command | Effect |
|---|---|
| `jj bookmark create NAME -r X` | Create a new bookmark (fails if it exists). Default target `@`. |
| `jj bookmark set NAME -r X` | Create or move by name. Default target `@`. |
| `jj bookmark move NAME --to X` | Move existing bookmark(s) by name |
| `jj bookmark move --from A --to X` | Move whichever bookmarks currently point at `A` |
| `jj bookmark advance [--to X]` | Move the nearest bookmarks *below* the target forward to it (default target `@`; selection set by `revsets.bookmark-advance-from`, default `heads(::to & bookmarks())`) |
| `jj bookmark rename OLD NEW` | Rename |
| `jj bookmark delete NAME` | Delete locally **and mark the deletion to be pushed** (next push deletes it on the remote) |
| `jj bookmark forget NAME` | Forget locally **without** propagating a deletion |
| `jj bookmark track NAME@REMOTE` or `NAME --remote R` | Link local `NAME` with a remote bookmark |
| `jj bookmark untrack NAME@REMOTE` | Unlink |
| `jj bookmark list [-a] [-r REVSET]` | Show bookmarks; `-a` includes all remote ones |

Alias: `jj b` = `jj bookmark`. Name arguments are glob patterns by default.

**Direction warning (0.48):** `set` and `move` now **always** move bookmarks backwards or sideways, with
only a *warning*. Older versions refused without `--allow-backwards`, which is now a deprecated no-op.
Moving a pushed bookmark backwards and pushing removes commits from the remote branch. Read warnings,
and run `jj git push --dry-run`.

**The most common agent mistake:** creating commits on top of a bookmark and expecting the bookmark to
follow. It doesn't. After finishing a stack:

```bash
jj bookmark set my-feature -r @-     # or: jj bookmark advance --to @-
```

### 7.2 Tracking

A local bookmark that **tracks** `name@origin`:

- is updated when `jj git fetch` brings new commits for it (if you didn't also move it locally;
  otherwise it becomes conflicted);
- is pushed by a plain `jj git push`;
- makes `name@origin` mutable (not covered by `untracked_remote_bookmarks()`).

Bookmarks you create and push with `-b`, `-c` or `--named` are **auto-tracked** when first pushed.
Clone sets up tracking for the default branch.

### 7.3 Conflicted bookmarks (`name??`)

A bookmark becomes conflicted when it was moved in two places at once, e.g. moved locally while the
remote also moved, or by two concurrent operations. Commands that need it to resolve to one commit
(`jj new main`) fail. Fix by setting it explicitly:

```bash
jj log -r 'main'              # shows the candidates
jj bookmark set main -r <the right commit id>
```

Decide which target is right based on intent (usually the remote one for `main`). Ask if it's unclear.

### 7.4 Remotes

```bash
jj git remote list
jj git remote add NAME URL
jj git remote remove NAME
jj git remote rename OLD NEW
jj git remote set-url NAME URL
```

Authentication is delegated to Git (jj shells out to `git` for network operations), so SSH keys,
credential helpers and `gh auth` work as usual. The minimum Git version is 2.42.

### 7.5 Fetching

```bash
jj git fetch                       # default remote(s) (git.fetch, else origin)
jj git fetch --remote upstream
jj git fetch --all-remotes
jj git fetch -b main               # only certain branches (flag is --branch)
jj git fetch --tracked             # only what's already tracked
```

What fetch does:

- Updates remote bookmarks (`main@origin`) and tags. Since 0.44 tags behave like bookmarks (`v1@origin`).
- Fast-forwards tracked local bookmarks that you haven't moved.
- If upstream **rewrote** commits that you have local descendants on top of, jj rebases your
  descendants onto the rewritten versions by change ID (0.42+).
- **Abandons** local commits that are no longer reachable from any remote ref, if they had come from
  the remote. This is controlled by `git.abandon-unreachable-commits` (default true). If `@` was one of
  them, you get a new empty `@`.

What fetch does **not** do: it does not rebase your work onto the new trunk (there is no `git pull`).
Do that yourself:

```bash
jj git fetch
jj rebase -b @ -o 'trunk()'        # or -s <root of your stack> -o 'trunk()'
jj log -r 'conflicts()'            # check!
```

### 7.6 Pushing

**What gets pushed.** For each bookmark being pushed, jj pushes the commits from the remote's current
position up to the bookmark's target. It never pushes descendants beyond the bookmark, and `@` is not
special.

| Command | Pushes |
|---|---|
| `jj git push` | Tracked bookmarks/tags pointing into `remote_bookmarks(remote=R)..@` (configurable via `revsets.git-push`) |
| `jj git push -b NAME` | Bookmark(s) matching `NAME` (glob); auto-tracks new ones |
| `jj git push -c X` (`--change`) | Creates a bookmark named from `templates.git_push_bookmark` (default `push-<short change id>`) pointing at `X`, then pushes it |
| `jj git push --named NAME=X` | Creates bookmark `NAME` at `X` and pushes it |
| `jj git push -r REVSET` | Bookmarks pointing at those revisions |
| `jj git push --tracked` | All tracked bookmarks and tags (including deletions) |
| `jj git push --all` | ⚠️ All bookmarks **and tags**, including new ones |
| `jj git push --deleted` | Propagate deleted bookmarks/tags |
| `jj git push --remote R` | Choose remote (default from `git.push`, else `origin` when there are several) |
| `jj git push --dry-run` | **Show what would happen; change nothing** |
| `-o KEY=VAL` | Git push options |

**Safety checks.** jj pushes with lease semantics, like `git push --force-with-lease`: it only updates a
remote bookmark if the remote still points where jj last saw it. If someone else pushed in the meantime,
the push fails. Run `jj git fetch`, look at the result, reconcile, and push again.

jj also **refuses** to push commits that:

- have an empty description (`--allow-empty-description` overrides);
- contain conflicts (`--allow-conflicts`);
- match `git.private-commits` (`--allow-private`);
- lack an author/committer.

Don't reach for the override flags to make a push "work". Each refusal usually means something is
genuinely unfinished.

**Force pushing is implicit.** If you rewrote commits a bookmark points to (amend, rebase), `jj git push`
will **force-update** the remote branch (with the lease check). That's how PR updates work in jj. It
also means a push can rewrite a shared branch if you rewrote commits others depend on. Keep rewrites to
your own unmerged branches.

**Typical PR flow:**

```bash
jj git fetch
jj rebase -b @ -o 'trunk()'
jj log -r 'trunk()..@'                     # review what you're about to ship
jj git push -c @- --dry-run
jj git push -c @-                          # prints the generated bookmark name
```

Updating the PR after review:

```bash
jj new <change-in-stack>      # or edit @ on top and use absorb/squash
# ... fixes ...
jj squash --into <change> -u  # fold fix-up into the right commit
jj git push -b push-<id> --dry-run
jj git push -b push-<id>
```

**Tags.** Since 0.44, tags can be tracked, tracked tags are pushed by default, and `--all` includes tags.
Create with `jj tag set NAME -r X`, remove with `jj tag delete NAME`. Don't create or push tags unless
asked: tags often trigger releases.

### 7.7 Cloning and initializing

```bash
jj git clone URL [DEST]            # colocated by default (git.colocate)
jj git init                        # new repo, colocated by default
jj git init                        # inside an existing Git repo: starts using jj on it
jj git init --git-repo=PATH        # back a jj repo with an existing/bare Git repo
```

Initializing jj in someone's existing Git checkout changes their repo. Ask first.

---

## 8. Conflicts

### 8.1 How they arise and how to find them

Rebase, merge (`jj new A B`), squash, absorb, fetch-triggered rebases, and `jj converge` can all
produce conflicts. Nothing stops; the conflict is stored in the affected commit **and propagates to
its descendants** until it's resolved.

```bash
jj log -r 'conflicts()'       # which commits are conflicted
jj st                         # conflicts in @ (and conflicted bookmarks)
jj resolve --list [-r X]      # conflicted files in a revision
```

In `jj log`, conflicted commits are labeled `(conflict)`.

### 8.2 What conflict markers look like

When a conflicted commit is checked out, jj writes markers into the files. The default `diff` style
looks like:

```
<<<<<<< Conflict 1 of 1
%%%%%%% Changes from base to side #1
 apple
-grape
+grapefruit
 orange
+++++++ Contents of side #2
APPLE
GRAPE
ORANGE
>>>>>>> Conflict 1 of 1 ends
```

Read it as: "apply the diff in the `%%%%%%%` section to the snapshot in the `+++++++` section".
The resolution here is `APPLE / GRAPEFRUIT / ORANGE`. Conflicts with more than two sides show one
snapshot and several diff sections. If file content itself looks like a marker, jj uses longer marker
lines.

Other styles (via `ui.conflict-marker-style`):

- `snapshot`: each side in full under `+++++++`, the base under `-------`.
- `git`: Git's diff3 style (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`). Two-sided conflicts only;
  falls back to `snapshot` otherwise.

You can pass `--config ui.conflict-marker-style=git` on the command that checks out the conflict if
that format is easier for you to resolve, but the default is fine once you know how to read it.

### 8.3 Resolving (recommended procedure)

```bash
# 1. Put a working copy on top of the conflicted commit (keeps the resolution reviewable)
jj new kntqz
# 2. Edit each conflicted file: remove ALL markers, produce the intended content
# 3. Check
jj st                          # snapshot; conflict should be gone from @
jj diff --git                  # your resolution, as a diff against the conflicted parent
# 4. Fold the resolution into the conflicted commit
jj squash -u                   # keep the original commit's message
jj log -r 'conflicts()'        # descendants should now be resolved too (or show new conflicts)
```

Alternatively, `jj edit kntqz` and fix the files in place. That's simpler but harder to review.

**Partial resolution is fine.** jj re-parses markers on every snapshot. If you fix one hunk and leave
another, the commit stays conflicted with only the remaining hunk.

**Non-interactive whole-file resolution:**

```bash
jj resolve --tool :ours  PATH       # take one side for a file
jj resolve --tool :theirs PATH
```

Before relying on these, confirm in `jj help resolve` / the merge-tool config docs which side each name
means for your situation. Any other `jj resolve` invocation launches an external or TUI merge tool.
**Don't** run it without `--tool`.

To take one side wholesale from a specific revision: `jj restore --from <rev> PATH`.

### 8.4 Conflict pitfalls for agents

- **Don't run formatters, codegen or "fix all files" tools on conflicted files.** They can mangle markers
  into syntactically "valid" garbage that jj no longer recognizes as a conflict.
- **Don't leave markers in files and move on.** Search for them (`<<<<<<<`, `%%%%%%%`, `+++++++`,
  `>>>>>>>`) before declaring success, and confirm with `jj log -r 'conflicts()'`.
- Conflicts involving file-vs-directory or symlinks are poorly supported. Ask a human if you hit one.
- A conflicted commit cannot be pushed without `--allow-conflicts`. Don't use that flag to "get it through".
- Resolve **from the bottom of the stack up**: fixing the earliest conflicted commit often resolves (or
  changes) the conflicts above it.

---

## 9. Undo, the operation log, and recovery

### 9.1 Commands

| Command | Effect |
|---|---|
| `jj op log` | List operations (newest first): ID, time, user, command. `-n N`, `--op-diff`, `-p` |
| `jj op show [OP] [-p]` | What an operation changed (default: latest). Use this to verify your last command. |
| `jj undo` | Undo the last operation. Repeated calls keep going back, like an editor. |
| `jj redo` | Redo the most recently undone operation |
| `jj op revert OP` | Create a new operation that reverts one specific earlier operation (`jj undo OP` is the deprecated spelling) |
| `jj op restore OP` | Create a new operation that restores the **whole repo** to its state at `OP` |
| `jj --at-op OP <cmd>` | Run a read-only command against the repo as it was at `OP`, e.g. `jj --at-op OP log` |
| `jj op abandon ...` | ⚠️ Permanently discards operation history. Don't. |
| `jj op integrate OP` | Integrate an operation created with `--no-integrate-operation`. Advanced; avoid. |

Since 0.46, `jj undo`/`jj redo` refuse to undo operations made in **other workspaces** unless you pass
`--allow-cross-workspace`. Don't pass it: it would undo another agent's work.

### 9.2 What undo does and doesn't cover

- ✅ Commits, descriptions, rebases, abandons, bookmark moves, working-copy commit position, and the
  files on disk (they're updated to match).
- ✅ Recording of fetched remote-bookmark state.
- ❌ **Anything outside the repo.** A `jj git push` already happened on the server. Undoing it only
  rewinds jj's local record of the remote. You'd then need another (force) push to change the server,
  which needs human approval.
- ❌ Ignored files and files jj never snapshotted (e.g. new files over the size limit).
- ⚠️ Edits you made *after* the last snapshot. Like other commands, `jj undo` snapshots the working
  copy first, and that snapshot is itself an operation, which can change what "the last operation"
  is. Run `jj st` first, then check `jj op log`. When in doubt, target the exact operation with
  `jj op revert <id>` or `jj op restore <id>` instead of a bare `jj undo`.

### 9.3 Recovering lost work

```bash
# "I rewrote/abandoned something and want the old version back"
jj evolog -r kntqz            # earlier commit IDs of this change
jj op log                     # or find the operation before the mistake
jj undo                       # if it was the last thing you did

# Bring back an old version's content into the current change
jj restore --from <old_commit_id> --into kntqz

# Or resurrect the old version as its own commit
jj duplicate <old_commit_id> -o @-     # check `jj duplicate --help` for destination flags

# Inspect the repo as it was before a mistake
jj --at-op <op_id> log
jj --at-op <op_id> diff -r kntqz --git
```

Hidden commits stay addressable **by commit ID** (from `evolog`, `op show` or `op log -p`). They are not
addressable by change ID, which resolves only to visible commits.

---

## 10. Workspaces, concurrency, and multiple agents

### 10.1 Workspaces

A workspace is an additional working directory attached to the same repo, with its own `@`. It's the
right tool for running several agents (or an agent plus a human) on one repo.

```bash
jj workspace add ../repo-agent2 --name agent2 -r 'trunk()' -m "agent2: task description"
jj workspace list
jj workspace root --name agent2
jj workspace update-stale          # refresh a workspace whose @ was rewritten elsewhere
jj workspace forget agent2         # detach from repo; files stay on disk
jj workspace remove agent2         # ⚠️ forget AND delete the directory (0.46+)
jj workspace rename NEW            # rename current workspace
```

- **Default parent (0.48+):** with no `-r`, the new workspace's `@` is created on the **closest immutable
  ancestor** of the current `@` (`revsets.workspace-add`, default `heads(::@ & immutable())`), typically
  trunk. Older versions put it on `@-`. Pass `-r` explicitly so the result doesn't depend on the version.
- In colocated repos, `--colocate`/`--no-colocate` controls whether a matching Git worktree is created
  (0.46+).
- A workspace's `@` is visible to others as `NAME@` in revsets (e.g. `jj log -r 'agent2@'`).
- `jj workspace remove` snapshots tracked changes first, but **deletes ignored files**
  (build output, `.env`, local configs). It can't remove the main workspace.

### 10.2 Stale working copies

If workspace B rewrites the commit that is workspace A's `@` (e.g. rebases it), A's files on disk no
longer match its `@`. A is **stale**. The next command in A says so; run `jj workspace update-stale`
there. If the operation that A's working copy was based on was lost (e.g. via `jj op abandon`),
`update-stale` creates a recovery commit holding A's files.

An interrupted command (Ctrl-C, killed process) can also leave a workspace stale.

### 10.3 How concurrency works

jj is **lock-free**. Each command reads the latest operation, works from that consistent snapshot, and
writes a new operation. If two commands ran concurrently, the operation log gets two heads. The next
command **merges them automatically** (a 3-way merge of the repo views). Conflicting outcomes become
visible conflicts: conflicted bookmarks (`name??`) or divergent changes.

Caveats from the jj docs:

- The Git backend is not fully lock-free. Corruption is possible in rare cases (`jj debug reindex` is
  the documented recovery).
- Syncing a repo with rsync/NFS/Dropbox isn't well tested, especially when colocated.

### 10.4 Rules for multi-agent setups

1. **One agent per workspace, one workspace per agent.** Never let two agents run mutating jj commands
   in the same directory at once. Snapshots race with file edits.
2. **Don't edit files while a jj command is running in that workspace.** jj may be rewriting those
   files (rebase, `new`, `edit`, `undo`).
3. **Partition the commit graph.** Each agent works on its own changes, branching from an immutable base
   (trunk). Never rewrite (`describe`, `squash --into`, `rebase`, `abandon`, `absorb`) commits owned by
   another workspace. Doing so makes their workspace stale or creates divergent changes.
4. **Use distinct bookmark names** per agent (e.g. `agent2/fix-parser`).
5. **Don't use `--allow-cross-workspace`** with undo/redo.
6. **Coordinate integration through one owner**: e.g. a lead agent or human rebases and merges others'
   stacks after they finish.
7. For running tests on many commits in parallel, prefer `jj run --ignore-changes -j N` over hand-made
   workspaces.

### 10.5 Divergent changes

If you see a change marked **divergent** in `jj log` (same change ID, two commits):

```bash
jj log -r 'kntqz'                          # shows both, with different commit IDs
jj diff --from <commit_a> --to <commit_b> --git    # how they differ
jj converge --no-interactive               # try automatic convergence (0.45+); exits without changes if it needs input
jj abandon <commit_id_of_unwanted_copy>    # or pick one explicitly
```

`jj converge` (interactive by default) merges divergent copies into one revision, moves bookmarks, and
may introduce file conflicts. If `--no-interactive` can't resolve it, report to the human rather than
guessing.

---

## 11. Git interoperability (colocated repos)

### 11.1 How colocation behaves

- jj automatically imports Git ref changes and exports jj changes to Git refs on every command.
- Git's `HEAD` points at `@-` (your working-copy commit's parent), usually **detached**. That's normal.
  Don't "fix" it with `git checkout`.
- Git's view of uncommitted changes roughly equals the contents of `@`. Since 0.47, commands like
  `jj describe` no longer reset Git's staging area; `jj new @-` still does.
- jj bookmarks ↔ Git branches. Remote bookmarks ↔ Git remote-tracking refs.
- Non-colocated repos keep the Git store inside `.jj/`. `jj git import`/`jj git export` are manual sync
  commands, and in colocated workspaces those manual commands are disabled by default because syncing is automatic.

### 11.2 Safe and unsafe Git commands in a colocated repo

| Safe (read-only) | Unsafe (mutate state jj is managing) |
|---|---|
| `git log`, `git show`, `git diff <a> <b>`, `git blame`, `git grep`, `git ls-files`, `git rev-parse`, `git cat-file`, `git remote -v` | `git commit`, `git add`, `git checkout`/`switch`, `git reset`, `git rebase`, `git merge`, `git pull`, `git stash`, `git cherry-pick`, `git branch -d/-f`, `git push`, `git gc --prune=now`, `git clean -fdx` |

Mixing jj and Git writes can produce surprising results: divergent changes, bookmark conflicts, lost
staging state. Use the jj equivalent. `git clean -fdx` deletes ignored files *and* anything jj hasn't
snapshotted yet.

`git status` and `git diff` (no args) "work" but describe Git's index-based view, which is not how jj
sees the world. Use `jj st` / `jj diff` to make decisions.

### 11.3 Git features jj doesn't support (or only partly)

| Feature | Status |
|---|---|
| **Hooks** (pre-commit, commit-msg, pre-push) | **Not run.** Run checks yourself. |
| `.gitattributes` (LFS, filters, `eol`, `merge=`) | Not supported. jj has its own `working-copy.eol-conversion`. **Don't use jj on LFS repos without human confirmation.** |
| Submodules | Not managed by jj; jj won't update them |
| Staging area / partial staging | No equivalent; use commits |
| Git's sparse checkout | No; use `jj sparse` |
| `.gitignore`, `core.excludesFile`, `.git/info/exclude` | ✅ Supported (there is no `.jjignore`) |
| Remote auth, SSH, credential helpers | ✅ Via `git` subprocess |
| Signing | ✅ Configurable (`signing.*`, `jj sign`) |
| Worktrees | jj workspaces can create matching Git worktrees in colocated repos (0.46+) |

---

## 12. What jj does NOT do

A consolidated list of Git habits and assumptions that don't hold in jj.

**Recording changes**

- No staging area, no `add`, no partial staging. Everything in the working tree that isn't ignored is in `@`.
- No "untracked files" list for new files: they're tracked on the next snapshot.
- New files larger than `snapshot.max-new-file-size` (default **1 MiB**) are **not** snapshotted. jj
  warns and leaves them untracked. Existing tracked files have no limit.
- Snapshots don't happen on save. They happen when a jj command runs (or via watchman if configured).
- No stash. Use `jj new` to start something else; your previous work stays in its own commit.
- `jj commit` doesn't require anything to be "staged", and an empty commit is valid.

**Branches and history**

- No current branch, no `HEAD`-on-branch. Bookmarks don't advance when you add commits.
- No "rebase in progress", `--continue`, `--abort` or `--skip`. Every command completes atomically.
- No interactive `rebase -i` script. Use `rebase -r/-A/-B`, `squash`, `split`, `abandon`, `describe`
  (`jj arrange` is a TUI; avoid it).
- No `pull`. It's `jj git fetch` followed by an explicit `jj rebase`.
- Conflicts don't block anything, and **nothing stops you from building on top of conflicted commits**.
  You have to check.
- `jj diff` with no arguments compares `@` to its parent, not "working tree vs index".
- `jj log` without `-r` doesn't show all history.

**Safety nets and their limits**

- `jj undo` doesn't touch remotes, ignored files, or anything outside the repo.
- jj never pushes automatically. Pushing only happens on `jj git push` (or `jj gerrit upload`).
- Push won't send conflicted, undescribed or private commits unless forced with flags.
- Immutability protects trunk and tags, but **not** your tracked, pushed feature branches.
- No hooks, no `.gitattributes` processing, no LFS.

---

## 13. Things agents must avoid

### 13.1 Commands that hang (interactive)

| Avoid | Use instead |
|---|---|
| `jj describe` (no `-m`) | `jj describe -m "..."` or `--stdin` |
| `jj commit` (no `-m`) | `jj commit -m "..."` |
| `jj squash` when both sides have descriptions | `jj squash -m "..."` or `jj squash -u` |
| `jj split` (no paths), `jj split -i`, `--tool` | `jj split PATHS -m "..."` |
| `jj commit -i`, `jj restore -i`, `jj absorb -i`, any `--tool` | Path-based forms |
| `jj diffedit` | `jj restore` / edit files + `jj squash` |
| `jj arrange` | `jj rebase -r ... -A/-B ...` |
| `jj resolve` (no `--tool :ours/:theirs`) | Edit files; `jj resolve --tool :ours PATH` |
| `jj converge` | `jj converge --no-interactive`, or abandon explicitly |
| `jj next` / `jj prev` with several candidates | `jj new X` / `jj edit X` |
| `jj config edit`, `jj sparse edit`, `jj file edit` | Ask the user / use non-editor commands |
| Pager-enabled output | `--no-pager` / `JJ_PAGER=cat` |

### 13.2 Commands that need a human's approval

Treat these as outward-facing or hard to reverse. Do them only when the user asked for them or your
operating instructions explicitly allow them:

- `jj git push` (any form). Especially `--all`, `--deleted`, `--tracked`, pushes after rewriting
  shared commits, and any override flag (`--allow-empty-description`, `--allow-conflicts`, `--allow-private`).
- `jj bookmark delete` on a pushed bookmark (the next push deletes it on the remote).
- `jj tag set` / `jj tag delete` / pushing tags.
- Anything with `--ignore-immutable`.
- `jj op abandon`, `jj workspace remove`, `jj workspace forget` of a workspace you didn't create.
- `jj git init` in an existing repo; `jj git remote add/remove/set-url`.
- Changing user or repo config (`jj config set`).
- `jj metaedit --author`/`--update-author` on others' commits, `jj sign`/`jj unsign`.
- `jj undo --allow-cross-workspace` or undoing operations you didn't make.

### 13.3 Mistakes that silently produce wrong results

1. **Forgetting `jj new` before starting a new task.** Your edits land in whatever `@` was (possibly a
   commit that's already described, or even pushed). Fix: `jj split PATHS -m ...`, or move the stray
   changes with `jj squash --from @ --into <new change> PATHS`.
2. **Assuming the bookmark moved.** Push sends the old commits. Check with `jj log -r 'bookmarks()'`
   or `jj git push --dry-run`.
3. **Pushing `@` when `@` is empty.** Push `@-` (or the right change).
4. **Leaving junk in the working tree.** Temp files, logs, coverage reports, `node_modules` without an
   ignore rule, `.env` files and credentials all end up in `@`, and then in history and on the remote.
   Put scratch files outside the repo (e.g. `$TMPDIR`) or in an ignored path. Run `jj st` before every
   push.
5. **Committing a secret.** `jj file untrack` alone doesn't remove it from *history*: it's still in the
   commit where it was first snapshotted. Add the path to `.gitignore`, `jj file untrack` it, remove it
   from every commit that contains it (e.g. `jj restore --from <parent> --into <that commit> PATH`, or
   `jj squash`), verify with `jj log -r 'files("PATH")'`, and tell the human. If it was already pushed,
   rewriting history doesn't help; the secret must be rotated.
6. **Parsing default output.** Default `jj diff` is word-diff, `jj log` has graph glyphs, IDs are
   shortest-unique and change as the repo grows. Use `--git`, `--no-graph`, `-T`, and longer IDs.
7. **Caching commit IDs across rewrites.** After `describe`, `squash`, `rebase` or `absorb`, commit IDs
   are different. Use change IDs.
8. **Not checking for conflicts** after rebase/fetch/squash/absorb, then building on top.
9. **Using `jj edit` on an old commit and forgetting.** Every later file change rewrites that commit.
   Check `jj log -r @` before editing files.
10. **Running a bare `jj restore`** to "clean up" one file. It discards *everything* in `@`.
11. **`jj abandon` on a bookmarked commit**, which deletes the bookmark. A later `--deleted`/`--tracked`
    push then deletes the remote branch. Use `--retain-bookmarks` when appropriate.
12. **Revsets that match more than intended** in rewriting commands (`describe`, `abandon`, `rebase -r`,
    `jj run`). Preview with `jj log -r '<expr>'` first.
13. **Unquoted revsets/filesets** in the shell (`|`, `&`, `~`, `(` get interpreted by the shell).
14. **Running Git write commands** in a colocated repo.
15. **Using `-d`** from older docs. Current syntax is `-o/--onto`.
16. **Using `--quiet`** and then missing the "Rebased N descendant commits" / conflict notices.
17. **Running formatters across the whole repo** inside the working copy. Every touched file becomes
    part of your change. Limit tools to the files you changed, or use `jj fix` / `jj run` deliberately.
18. **Working while another process edits the same workspace** (IDE auto-format on save, file watchers
    that run `jj`, another agent).
19. **Overriding push safety checks** instead of fixing the cause (empty description, conflicts, private
    commits, stale lease).
20. **Leaving piles of empty commits.** Repeated `jj new` without edits stacks empty changes. Clean up with
    `jj abandon` (after checking `jj log -r 'empty() & mutable() & ~merges() & ~@'`).

---

## 14. Recipes for common agent tasks

### 14.1 Start a task cleanly

```bash
jj st                                    # make sure @ is what you expect
jj git fetch                             # optional: refresh remote state
jj new 'trunk()' -m "feat(parser): support trailing commas"
```

If `@` had unrelated work, it stays in its own commit. You've moved away from it, not discarded it.

### 14.2 Checkpoint as you go

```bash
jj commit -m "feat(parser): support trailing commas"   # finish this piece; new empty @ on top
# keep working; next piece goes into the new @
jj describe -m "test(parser): trailing comma cases"     # name the in-progress piece
```

### 14.3 Amend an earlier commit in your stack

```bash
jj new kntqz                     # temporary change on top of the commit to fix
# edit files
jj squash -u                     # fold into kntqz, keep kntqz's message; descendants auto-rebase
jj log -r 'conflicts()'          # verify
jj edit <previous @ change id>   # go back where you were (or: jj new <top of stack>)
```

Or, from the top of the stack: make the edits in `@`, then
`jj squash --into kntqz -u PATHS` (or `jj absorb`) to send them to the right commit.

### 14.4 Reword, reorder, drop

```bash
jj describe -r kntqz -m "better message"
jj rebase -r kntqz -B mlpqr       # move kntqz to just before mlpqr
jj rebase -r kntqz -A mlpqr       # move kntqz to just after mlpqr
jj abandon kntqz                  # drop it (its changes vanish from descendants)
```

### 14.5 Split a mixed change by file

```bash
jj split -r kntqz src/parser.rs src/lexer.rs -m "parser+lexer: trailing commas"
# remaining files stay in a child commit with the original message; reword if needed:
jj describe -r 'kntqz+' -m "docs: mention trailing commas"   # check `jj log` first: kntqz+ must be exactly one commit
```

### 14.6 Move some files from @ into a different commit

```bash
jj squash --from @ --into kntqz -u src/parser.rs
```

### 14.7 Sync with trunk

```bash
jj git fetch
jj rebase -b @ -o 'trunk()'
jj log -r 'conflicts()'
```

If you have several stacks: `jj rebase -s 'roots(trunk()..mine())' -o 'trunk()'`. Preview the revset first.

### 14.8 Open a PR

```bash
jj log -r 'trunk()..@-' -T 'builtin_log_oneline'   # review (or plain `jj log -r ...`)
jj diff --from 'trunk()' --to @- --stat
jj git push -c @- --dry-run
jj git push -c @-               # creates & pushes push-<changeid>
```

With a chosen name: `jj bookmark create my-feature -r @-` then `jj git push -b my-feature`,
or in one step `jj git push --named my-feature=@-`.

### 14.9 Update a PR after review

```bash
jj git fetch
# make fixes in @ on top of the stack, then distribute them:
jj absorb                            # or: jj squash --into <change> -u PATHS
jj interdiff --from <old_commit_id> --to <change>   # review what changed since last push (old id from evolog)
jj bookmark list my-feature          # confirm it points where you expect (rewrites carry it along)
jj git push -b my-feature --dry-run
jj git push -b my-feature
```

If you added *new* commits on top of the bookmark, move it first:
`jj bookmark set my-feature -r @-`.

### 14.10 Resolve conflicts after a rebase

See [8.3](#83-resolving-recommended-procedure). Start with the **lowest** conflicted commit:
`jj log -r 'roots(conflicts())'`.

### 14.11 Undo a mistake

```bash
jj op log -n 5               # what happened
jj op show -p                # details of the latest operation
jj undo                      # step back (repeat to go further)
jj redo                      # if you went too far
```

### 14.12 Throwaway experiment

```bash
jj new -m "experiment: try alternative parser"
# ... hack ...
jj abandon @                 # discard; you get a new empty @ on the same parent
# or keep it around and go back:
jj new <where you were>
```

### 14.13 Remove a file you accidentally tracked

```bash
echo 'debug.log' >> .gitignore
jj file untrack debug.log    # file stays on disk, leaves @
jj st
# if it's also in earlier commits of your stack, remove it from those too (see 13.3 #5)
```

### 14.14 Look at a file at another revision without checking it out

```bash
jj file show -r 'trunk()' src/parser.rs
jj diff --from 'trunk()' --to @ --git src/parser.rs
```

### 14.15 Run tests on every commit of your stack

```bash
jj run -r 'trunk()..@-' --ignore-changes -- cargo test
```

### 14.16 Hand off to the human

End in a clean, explainable state:

```bash
jj st                                   # @ empty or clearly described
jj log -r 'trunk()..@' --no-pager       # the stack you produced
jj log -r 'conflicts()'                 # should be empty
```

Report: change IDs and messages, bookmarks created or moved, anything pushed (or not), and anything
left unresolved.

---

## 15. Full command reference

"Agent-safe" means safe to run unattended with the non-interactive form shown. 🔒 = needs human
approval in most setups. 🖥️ = opens an editor/TUI by default.

### Working with changes

| Command | What it does | Agent notes |
|---|---|---|
| `jj new [REVS] [-m] [-A/-B] [--no-edit]` | New empty change (merge if several parents) | ✅ |
| `jj describe [REVS] -m/--stdin` (`desc`) | Set description | 🖥️ without `-m`/`--stdin` |
| `jj commit [-m] [PATHS]` (`ci`) | Describe `@` and start new `@`; with paths, split | 🖥️ without `-m` |
| `jj edit REV` | Make `REV` the working-copy commit | ✅ but remember you're editing `REV` |
| `jj next` / `jj prev [--edit] [N]` | Move `@` to child/parent | May prompt; prefer explicit revs |
| `jj squash [-r/--from/--into] [-m/-u] [PATHS]` | Move changes between commits | 🖥️ when both descriptions are non-empty and no `-m`/`-u` |
| `jj split [-r] PATHS -m [-p] [-o/-A/-B]` | Split a commit | 🖥️ without paths (diff editor) and without `-m` |
| `jj absorb [--from] [--into] [PATHS]` | Distribute changes to ancestors that last touched the lines | ✅; verify with `op show -p` |
| `jj restore [--from] [--into] [-c] [PATHS]` | Copy content from another revision | ⚠️ bare form discards all of `@` |
| `jj abandon [REVS] [--retain-bookmarks] [--restore-descendants]` | Drop commits | Deletes bookmarks by default |
| `jj rebase -b/-s/-r X -o/-A/-B D` | Move commits | Check conflicts after |
| `jj duplicate REVS [-o/-A/-B]` | Copy commits | ✅ |
| `jj revert -r REVS -o/-A/-B D` | Add inverse commit(s) | ✅ |
| `jj parallelize REVS` | Make a chain siblings | ✅ |
| `jj simplify-parents -r REVS` | Remove redundant parent edges | ✅ |
| `jj metaedit [REVS] ...` | Edit metadata only | 🔒 for authorship changes |
| `jj diffedit` | Edit a commit's diff in a diff editor | 🖥️ avoid |
| `jj arrange` | Interactive graph arrangement | 🖥️ avoid |
| `jj fix [-s REVS]` | Run configured formatters over commits | Rewrites commits; needs `fix.tools` config |
| `jj run -r REVS [--ignore-changes] -- CMD` | Run a command per revision; amend results | Rewrites unless `--ignore-changes` |
| `jj converge [--no-interactive]` | Merge divergent copies of a change | 🖥️ without `--no-interactive` |
| `jj sign` / `jj unsign` | Signatures | 🔒 may prompt |
| `jj bisect run ...` | Bisection | ✅ with a test command |

### Inspecting

| Command | What it does |
|---|---|
| `jj status` (`st`) | Working-copy summary, conflicts |
| `jj log [-r] [-n] [--no-graph] [-T] [-p/-s/--git]` | Commit graph |
| `jj show [REVS] [--git/-s/--stat]` | One commit's message and diff |
| `jj diff [-r \| --from --to] [--git/-s/--stat/--name-only] [PATHS]` | Diffs |
| `jj interdiff --from A --to B` | Compare two commits' diffs |
| `jj evolog [-r] [-p]` | A change's version history |
| `jj file show/list/annotate/search` | File contents, listing, blame, search |
| `jj root` | Workspace root |
| `jj version` / `jj --version` | Version |
| `jj help [-k TOPIC] [CMD]` | Documentation |

### Files and working copy

| Command | What it does | Notes |
|---|---|---|
| `jj file track PATHS` | Track paths (needed only if `snapshot.auto-track` is restricted) | |
| `jj file untrack PATHS` | Stop tracking (must also be ignored to stick) | |
| `jj file chmod x\|n PATHS` | Executable bit | |
| `jj file delete` | Delete files in a revision | 0.46+ |
| `jj file edit` | Edit a file in any revision | 🖥️ |
| `jj sparse list/set/reset/edit` | Sparse checkout patterns | `edit` 🖥️ |
| `jj util snapshot` | Force a snapshot | Replaced `jj debug snapshot` |
| `jj workspace update-stale` | Refresh a stale working copy | |

### Bookmarks and tags

| Command | What it does | Notes |
|---|---|---|
| `jj bookmark list [-a]` | List | |
| `jj bookmark create NAME [-r]` | Create | |
| `jj bookmark set NAME [-r]` | Create or move | Moves backwards/sideways with only a warning (0.48) |
| `jj bookmark move NAMES [--to] \| --from REVS` | Move existing | Same warning |
| `jj bookmark advance [NAMES] [--to]` | Move nearest bookmarks forward | |
| `jj bookmark rename OLD NEW` | Rename | |
| `jj bookmark delete NAME` | Delete + propagate on push | 🔒 if pushed |
| `jj bookmark forget NAME` | Forget locally only | |
| `jj bookmark track/untrack NAME@REMOTE` | Tracking | |
| `jj tag list/set/delete/track/untrack` | Tags | 🔒 for set/delete/push |

### Git and remotes

| Command | What it does | Notes |
|---|---|---|
| `jj git clone URL [DEST]` | Clone (colocated by default) | |
| `jj git init [--git-repo PATH]` | Init | 🔒 in an existing repo |
| `jj git fetch [--remote] [-b] [--tracked] [--all-remotes]` | Fetch | May rebase/abandon local commits; check after |
| `jj git push [...] [--dry-run]` | Push | 🔒 |
| `jj git remote list/add/remove/rename/set-url` | Remotes | 🔒 for changes |
| `jj git import` / `jj git export` | Manual sync (non-colocated) | Rarely needed |
| `jj git root` | Path of the backing Git repo | |
| `jj gerrit upload` | Upload to Gerrit | 🔒 |

### Operations

| Command | What it does | Notes |
|---|---|---|
| `jj op log` | History of operations | |
| `jj op show [OP] [-p]` | Detail of an operation | |
| `jj op diff --from --to` | Compare two operations | |
| `jj undo` / `jj redo` | Step back/forward | Local only |
| `jj op revert OP` | Revert one operation | |
| `jj op restore OP` | Restore whole repo to an operation | |
| `jj op abandon` | Discard op history | 🔒 avoid |
| `jj op integrate OP` | Integrate a detached operation | Advanced |

### Configuration and utilities

| Command | What it does | Notes |
|---|---|---|
| `jj config list/get` | Read config | |
| `jj config path --user/--repo/--workspace` | Locate config files | Repo/workspace config lives outside the repo (0.38+) |
| `jj config set/unset` | Write config | 🔒 |
| `jj config edit` | Edit config in editor | 🖥️ |
| `jj config gc` | Clean up config for deleted repos/workspaces | |
| `jj util completion/gc/...` | Misc | `util gc` prunes unreachable data: 🔒 |

---

## 16. Renamed and removed commands (for reading old docs)

Blog posts, Stack Overflow answers and model training data often show older jj. Translate:

| Old | Current |
|---|---|
| `jj branch ...` | `jj bookmark ...` |
| `jj obslog` | `jj evolog` |
| `jj backout` | `jj revert` (now requires `-o/-A/-B`) |
| `jj checkout X` / `jj co X` | `jj new X` |
| `jj merge A B` | `jj new A B` |
| `jj move --from A --to B` | `jj squash --from A --into B` |
| `jj unsquash` | `jj squash --from @- --into @` (or `jj restore` + `jj new`) |
| `jj cat`, `jj files`, `jj chmod`, `jj untrack` | `jj file show`, `jj file list`, `jj file chmod`, `jj file untrack` |
| `jj rebase -d D`, `--destination` | `jj rebase -o D`, `--onto` |
| `jj undo OP`, `jj op undo OP` | `jj op revert OP` |
| `jj git push --allow-new` | Removed (0.42). New bookmarks are auto-tracked when pushed with `-b`/`-c`/`--named`. |
| `jj bookmark set --allow-backwards` | Deprecated no-op (0.48); moves always allowed with a warning |
| `jj describe --no-edit/--reset-author/--author`, `jj commit --author/--reset-author` | Removed (0.42). Use `jj metaedit`. |
| `jj debug snapshot` | `jj util snapshot` (0.48) |
| `git.auto-local-bookmark`, `git.push-new-bookmarks` config | Removed (0.42) |
| `git.sign-on-push = true` | `revsets.git-sign-on-push` (0.47.1) |
| `jj git clone --fetch-tags` | `--tag=PATTERN` (0.44) |
| `jj bookmark track 'glob:foo*@origin'` | `jj bookmark track 'foo*' --remote origin` (0.43) |
| Git-style symbols like `refs/heads/main` in revsets | No longer resolve (0.43); use `main` |
| `git_head()`, `git_refs()` revsets | Removed (0.43) |

---

## 17. Checklists

### Before starting work

- [ ] `jj --version` (know which syntax applies)
- [ ] `jj root` and `jj st` (right repo, no surprises in `@`, no conflicts)
- [ ] `jj log` (where `@` sits; are you inside someone's commit?)
- [ ] Pager and editor neutralized (`--no-pager`/`JJ_PAGER=cat`, always `-m`, optionally `JJ_EDITOR=true`)
- [ ] `jj new <base> -m "..."` for the new task
- [ ] Scratch files go outside the repo or into ignored paths

### After each rewriting command

- [ ] `jj st` (snapshot and current state)
- [ ] `jj log -r 'conflicts()'` (empty?)
- [ ] `jj op show -p` when the effect isn't obvious
- [ ] Bookmarks still point where you expect (`jj bookmark list`)

### Before pushing (🔒 if approval is required)

- [ ] No stray files: `jj diff --from 'trunk()' --to <rev> --stat`
- [ ] No secrets, no large/generated files
- [ ] Every commit has a real description: `jj log -r 'trunk()..<rev>'`
- [ ] No conflicts in the range
- [ ] Bookmark points at the intended commit (usually `@-`, not empty `@`)
- [ ] Tests/linters run manually (hooks don't run)
- [ ] `jj git fetch` then `jj git push ... --dry-run` reviewed

### Before handing back to the human

- [ ] `@` is empty or clearly described
- [ ] Stack is linear and minimal, with no leftover empty commits
- [ ] Report change IDs, bookmarks touched, what was pushed, and any unresolved issues
- [ ] Mention any operation they might want to undo (`jj op log` IDs)

---

*Sources: jj 0.48.0 manual pages (`jj help`, mirrored at https://man.archlinux.org/man/jj.1.en), the
official documentation at https://docs.jj-vcs.dev/latest/ (working copy, conflicts, configuration,
concurrency), and the release notes at https://github.com/jj-vcs/jj/releases (0.41–0.48). The examples
were written from that documentation and were not executed against a live jj install. Always confirm
with `jj help <command>` for your installed version.*
