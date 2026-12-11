---
name: markdown-style
description: Write, edit, review, and lint Markdown and .md files in this
    repository's style; covers documentation, READMEs, formatting,
    headings, lists, links, and code fences. Use when creating or
    revising any Markdown file, including SKILL.md files.
---

# Markdown Style

Write Markdown that reads well in source and renders cleanly: simple,
consistent, and portable plain text. This skill distills
`markdown-style-guide.md` for agents writing or reviewing files here.

## When to use this skill

*   Creating or editing a Markdown file: documentation, a README, a guide,
    or a skill.
*   Reviewing Markdown for formatting, structure, links, or readability.
*   Formatting or linting Markdown before review or submission.

## When not to use this skill

*   Writing code in another language: use that language's style guide plus
    the repo-wide standard in `README.md` instead.
*   Producing raw HTML: prefer Markdown syntax wherever possible (see
    Workflow step 8).

## Prerequisites

*   `README.md` and `markdown-style-guide.md` read in full. The Markdown
    guide also governs how `SKILL.md` files themselves are formatted.
*   No Markdown linter or formatter is configured in this repository, and
    the guide names none. Verify wrapping, headings, and lists by hand (or
    with a project-provided tool, if one appears later).
*   A Markdown renderer or preview, if available, to confirm the rendered
    result. Absence of a renderer is no reason to skip the manual check.

## Workflow

1.  Read `README.md` first, then `markdown-style-guide.md` in full. The
    repo-wide review standard applies whatever language you are writing;
    the Markdown guide adds the formatting rules for `.md` files.
2.  Lay out the document: one H1 title in title case, close to the file
    name; a 1-3 sentence introduction; then H2 sections. Put miscellaneous
    links in a closing "See also" section. Add a `[TOC]` directive after
    the introduction only when the hosting supports it (for example
    Gitiles), never in `SKILL.md` files.
3.  Wrap prose at 80 characters. Lines with links, tables, headings, and
    code blocks may exceed 80 characters; wrap the surrounding text.
4.  Headings: ATX style, a space after the `#` run, and a blank line before
    and after. Use unique, complete names (for example `Foo summary`, not
    `Summary` twice). In standalone documents, give every heading an
    explicit `<a id="..."></a>` target, even where the implicit target
    would match, so edits cannot break inbound links.
5.  Lists: bullets use `*` plus three spaces; numbered items use real
    numbers (`1.`, `2.`, `3.` - never lazy `1.` repeated) plus two spaces.
    Indent wrapped text and nested items by four spaces per level.
6.  Code: use inline code spans for file names, commands, field names, and
    any text that should render literally or escape Markdown parsing (fake
    paths, example URLs). Use fenced blocks with a declared language for
    block code; never indented code blocks. Escape command newlines with a
    trailing `\`, and indent fences nested in lists by four extra spaces.
    When demonstrating fenced blocks containing backticks, wrap the
    demonstration in a longer tilde fence (as in Examples below).
7.  Links: wrap an informative phrase in the link text; never write "here",
    "link", or the bare URL. Shorten long destinations; use reference
    links only when the destination is long or repeated (in tables,
    prefer them to keep cells manageable), and define them after their
    first use, just before the next heading (at the end of the document
    when used in several sections). Strip unnecessary URL
    parameters. Avoid `../` relative paths; same-directory links and
    absolute paths are acceptable.
8.  Prefer Markdown to HTML. Use tables only for uniform, scannable
    two-dimensional data; use lists for prose-like data. Use images only
    when showing beats describing, always with descriptive alt text. Never
    self-close an `<iframe>`; close it explicitly.
9.  Preserve the original capitalization of product, tool, and binary
    names (for example `gShoe`, not `GShoe`).
10. Order clauses so skimming works: condition before action, action
    before reason ("Do X because Y", "If A, do B").
11. Verify before finishing. Re-read the file against every rule above:
    line lengths (80-column exceptions aside), trailing whitespace,
    heading spacing, list indentation, and declared fence languages. Say
    exactly which checks were run; never claim tool verification that did
    not happen. Treat inaccurate examples or commands as bugs.

## Examples

A minimal document in this style. The outer tilde fence keeps the inner
fenced block intact.

~~~~markdown
# Example Document

A short introduction tells a new reader what this is and why it matters.

## Setup

Install the tool, then run it:

1.  Run `example_tool init`.
2.  Run `example_tool build`.

*   See the [setup guide](https://example.com/setup) for details.

    ```shell
    $ example_tool run --config=very-long-config-value \
      --output=very-long-output-value
    ```

## See also

*   [Style guide](https://example.com/style)
~~~~

## Common pitfalls

❌ **Don't** number every item `1.` or use one-space bullets; wrapped text
    then misaligns and diffs get noisy.
✅ **Do** use real numbers, `*` plus three spaces, and a four-space indent
    for wrapped and nested text.

❌ **Don't** title links "here" or paste a long bare URL as the link text.
✅ **Do** wrap a descriptive phrase in the link; move long destinations to
    reference links defined after their first use.

❌ **Don't** use indented code blocks or fences without a language.
✅ **Do** use fenced blocks with the language declared; escape shell
    newlines with `\` so snippets copy-paste into a terminal.

❌ **Don't** use several H1s or underlined (setext) headings.
✅ **Do** use one H1, then ATX H2-or-deeper headings, with a space after
    `#` and blank lines around them.

❌ **Don't** force prose into a table, or reach for raw HTML to fix layout.
✅ **Do** present prose-like data as lists; reserve tables for uniform,
    scannable data, and prefer plain Markdown syntax.

## Best practices

*   Wrap prose at 80 characters; let links, tables, headings, and code
    blocks run long.
*   Leave no trailing whitespace. Break paragraphs with a blank line; use
    a trailing `\` only for a deliberate hard break.
*   Keep headings unique and complete so generated anchors stay stable.
*   Keep the source readable without rendering: real numbering,
    consistent four-space list indents, declared fence languages.
*   Prefer a small set of fresh, accurate docs; delete cruft in small
    batches instead of letting documentation sprawl.
*   Apply "better is better than best": make the small improving change
    now instead of blocking on perfection.

## Reference files

*   `markdown-style-guide.md` - the authoritative Markdown rules; also
    governs how `SKILL.md` files are formatted.
*   `README.md` - the repo-wide code review standard; applies to every
    language, Markdown included.
*   `skills/TEMPLATE.md` - the skeleton this skill follows; check it when
    a skill's structure is in question.
