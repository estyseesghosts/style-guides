# Skill template

A template for authoring a new skill in this repository. Copy the skeleton
below into a `SKILL.md` file, replace every `[placeholder]`, and delete the
guidance comments and sections that do not apply.

## How to use this template

1.  Copy the skeleton in the next section into `skills/<skill-name>/SKILL.md`
    (or alongside the other skills, following the layout you adopt).
2.  Set `name` to the skill's directory name in lowercase kebab-case.
3.  Write `description` so an agent can decide to load the skill: say *what*
    the skill does and *when* to use it, with the keywords a task would
    naturally contain.
4.  Keep the body concise. The agent reads the whole file, so every section
    must earn its place; move long material into `references/` or
    `examples/` files that are read only when needed.
5.  Verify every command and code sample actually runs before shipping.
    Inaccurate documentation is a bug.

## Skill skeleton

~~~markdown
---
name: [skill-name-in-kebab-case]
description: [One or two sentences: what the skill does and when an agent
    should use it. Include the keywords a user's task would naturally
    contain. Aim for under 500 characters.]
license: [Optional. E.g., "Complete terms in LICENSE.txt"]
---

# [Skill Title]

[One or two sentences: what this skill provides and the situation it is for.]

## When to use this skill

*   [Task or scenario that should trigger this skill.]
*   [Another triggering scenario.]

## When not to use this skill

*   [Scenario that sounds similar but belongs to a different skill or
    approach. Delete this section if there is nothing to disambiguate.]

## Prerequisites

*   [Required runtime, tool, or dependency, e.g. "Python 3.11+ with
    Playwright installed".]
*   [How to check availability, e.g. "Run `scripts/check_env.py --help`
    first."]

## Helper scripts

*   `scripts/[script_name].[ext]` - [One-line description of what it does
    and when to call it.]

**Always run scripts with `--help` first** to see usage. Do not read script
source unless a customized solution is truly necessary; these scripts can be
large and pollute the context window. Treat them as black boxes.

## Workflow

[Numbered steps for the common case, or a decision tree for branching
tasks:]

1.  [First concrete step, with the exact command if there is one.]
2.  [Second step.]
3.  [Third step.]

[Decision tree example:]

```text
User task → [Condition?]
    ├─ Yes → [Action]
    │         ├─ Success → [Next action]
    │         └─ Fails → [Fallback action]
    │
    └─ No → [Alternative action]
```

## Examples

[One minimal, complete, working example. Declare the language of every code
block.]

```[language]
[Example code that can be run as-is.]
```

## Common pitfalls

❌ **Don't** [Tempting but wrong approach, and why it fails.]
✅ **Do** [Correct approach, stated as an action.]

## Best practices

*   [Short, imperative guidance items. Prefer rules that change behavior
    over restatements of the obvious.]
*   [Another practice.]

## Reference files

*   **examples/** - [Examples showing common patterns:]
    *   `[file].py` - [What it demonstrates.]
*   **references/** - [Detailed material read only when needed, e.g. full
    API documentation or edge-case handling.]
~~~

## Field notes

*   `name`: lowercase kebab-case, matching the skill directory name. This is
    the stable identifier; do not change it after publishing.
*   `description`: the discovery mechanism. An agent chooses skills from this
    text alone, so be specific and include trigger keywords. Avoid
    first-person phrasing and marketing language.
*   Title: one H1, in title case, close to the skill name.
*   Body sections: start at H2. Use unique, complete heading names so deep
    links stay stable.
*   Commands: show them exactly as they should be run, with flags that make
    failures easy to diagnose.
*   Length: keep the whole `SKILL.md` small enough to read in one pass. If
    it is growing past a screen or two, split material into reference files.

## See also

*   `skills/SKILL.md` - A filled-in example (`webapp-testing`) to compare
    against this template.
*   `markdown-style-guide.md` - Formatting rules for this file and for the
    skill you write.