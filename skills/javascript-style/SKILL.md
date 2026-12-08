---
name: javascript-style
description: Write and review JavaScript and TypeScript (.js/.ts/.jsx/.tsx) in this repository's style: ES modules with named exports, const/let, single quotes, strict equality, and safe typing without any. Use for JS/TS code review, refactor, or new-file tasks.
---

# JavaScript and TypeScript Style

Write and review JavaScript/TypeScript following
`typescript-javascript-style-guide.md`, under the repo-wide review standard in
`README.md`: explainable behavior first, style second.

## When to Use This Skill

*   Writing or reviewing `.js`, `.ts`, `.jsx`, or `.tsx` files.
*   JS/TS code review, refactors, or new modules in this repo's style.
*   Deciding imports/exports, types, naming, or function style in JS/TS.

## When Not to Use This Skill

*   Code in other languages: use that language's skill. `README.md` still
    applies everywhere.
*   Generated, bundled, or minified code: mostly exempt from this guide
    (naming of hand-referenced identifiers still applies).
*   Markdown documents: use `markdown-style-guide.md` instead.

## Prerequisites

*   Node.js to run `.js` files. Check with `node --version`.
*   The TypeScript compiler (`tsc`) for `.ts`/`.tsx` files. Check with
    `tsc --version`. All TypeScript must pass type checking.
*   UTF-8 source files; ASCII space is the only whitespace character besides
    the line terminator.

## Workflow

1.  Read `README.md` and the relevant section of
    `typescript-javascript-style-guide.md`. Check the surrounding file and
    directory for established style, and identify entry points, callers,
    exports, and tests.
2.  Write or review per the rules below. Keep the diff focused: match the
    file's existing style where the guide is silent, and do not reformat
    unrelated code.
3.  Type-check TypeScript with `tsc --noEmit <file.ts>` and run JavaScript
    with `node <file.js>`; run the project's configured tests if present.
    Fix type errors by fixing types, never by suppression (see pitfalls).
4.  Self-review against Common Pitfalls, then report files changed, checks
    run with their results, and anything left unverified.

## Examples

Minimal TypeScript module. Save as `example.ts` and type-check with
`tsc --noEmit example.ts`:

```typescript
/** Options for formatting a greeting. */
export interface GreeterOptions {
  /** Name to greet. */
  name: string;
  /** Repeat count; defaults to 1. */
  repeat?: number;
}

/** Formats a greeting repeated `repeat` times. */
export function formatGreeting({
  name,
  repeat = 1,
}: GreeterOptions): string[] {
  if (repeat < 1) {
    throw new Error('repeat must be at least 1');
  }
  const lines: string[] = [];
  for (let i = 0; i < repeat; i++) {
    lines.push(`Hello, ${name}!`);
  }
  return lines;
}
```

Minimal JavaScript. Save as `example.js` and run with `node example.js`:

```javascript
const names = ['ada', 'grace', 'linus'];

// Log each name uppercased. Block body: the return value is unused.
names.forEach((name) => {
  console.log(name.toUpperCase());
});
```

## Common Pitfalls

*   ❌ **Don't** use `var`, loose `==`/`!=`, or omit semicolons and rely on
    automatic semicolon insertion.
    ✅ **Do** use `const`/`let`, `===`/`!==` (exception: `== null` covers both
    `null` and `undefined`), and end every statement with a semicolon.
*   ❌ **Don't** use default exports.
    ✅ **Do** use named exports only, so every import has one canonical name.
*   ❌ **Don't** reach for `any`, `{}`, or wrapper types `String`/`Number`/
    `Boolean` to make the compiler accept something.
    ✅ **Do** use `unknown` and narrow it, `Record<string, T>` or `object`
    where `{}` was tempting, and the lowercase primitive types.
*   ❌ **Don't** throw strings, reject promises with non-`Error` values, or
    leave empty `catch` blocks.
    ✅ **Do** `throw new Error(...)` (wrap causes with `{cause: e}`), assume
    caught values are `Error`s, and comment any catch that truly does
    nothing.
*   ❌ **Don't** silence the compiler with `x as Foo`, `y!`, double
    assertions, or `@ts-ignore`/`@ts-expect-error`/`@ts-nocheck`.
    ✅ **Do** write a runtime check (`instanceof`, a guard, a comparison);
    if an assertion is provably safe, comment why.
*   ❌ **Don't** use `new Array(n)`, `new Object()`, unfiltered `for...in`,
    or spread a class instance.
    ✅ **Do** use array/object literals or `Array.from`, iterate with
    `for...of Object.entries(...)`, and spread only plain objects.
*   ❌ **Don't** pass a named function directly to `map`/`filter` — array
    indices leak in as extra arguments.
    ✅ **Do** forward explicitly: `nums.map((n) => format(n))`.
*   ❌ **Don't** use `#private` fields, `namespace`, `require()`, `eval`,
    `with`, `debugger`, `const enum`, prototype manipulation, or edits to
    built-in objects.
    ✅ **Do** use TypeScript `private`/`readonly`, ES modules (with
    `import type` for types), and plain `enum`; standard ECMAScript only.

## Best Practices

### Files and modules

*   Order a file as: copyright (if any), `@fileoverview` JSDoc, imports,
    implementation — exactly one blank line between sections present.
*   Prefer relative imports within the project. Use named imports for
    frequent or clearly named symbols; namespace imports (`import * as x`)
    for large APIs with generic names. Default and side-effect imports only
    where genuinely needed.
*   Use `import type` / `export type` for type-only symbols. Never use
    `import()` types in annotations, `namespace`, or `require()`.
*   Minimize exported surface: export only what other modules use. Never
    `export let`; expose mutable state through a getter function instead.
    Do not create container classes just for namespacing.

### Declarations and functions

*   Declare with `const` by default; `let` only when reassigned. Never
    `var`, never use a variable before its declaration, one variable per
    declaration statement. Class declarations take no trailing semicolon.
*   Prefer function declarations for named functions. Use arrow functions
    for callbacks, nested functions, and explicitly typed signatures. Do
    not use function expressions (generators and deliberate `this`
    rebinding are the only exceptions).
*   Use a concise arrow body only when the return value is used; otherwise
    use a block body (or `void`). Never rely on implicit `this`: arrows or
    explicit parameters instead of `bind` or `const self = this`.
*   Keep functions small and focused; past roughly 40 lines, consider
    splitting. Use rest/spread instead of `arguments` or
    `Function.prototype.apply`, and no space after `...`.
*   Parameter defaults belong on the left-hand side of destructuring
    (`{str = 'default'} = {}`), must have no side effects, and optional
    destructured parameters default to `[]` or `{}` as appropriate.

### Control flow and iteration

*   Always use braced blocks (`if` may elide them only on one line). No
    assignment inside control conditions unless parenthesized to show
    intent. Omit grouping parentheses only when misreading is impossible.
*   Give every `switch` a final `default:` group; non-empty groups must not
    fall through. Keep `try` blocks tight around the throwing call.
*   Prefer `for...of` for arrays (counted `for` only when the index is
    needed) and `Object.keys`/`values`/`entries` for dictionaries. Never
    `for...in` over arrays.

### Types (TypeScript)

*   Define object shapes with `interface`, not type-literal aliases; use
    aliases for primitives, unions, and tuples. Annotate object literals
    at declaration (`const x: Foo = {...}`), not with `as Foo`, so excess
    or renamed fields error at the declaration site.
*   Rely on inference for trivial literals; annotate when the type aids
    reading or an export requires it (e.g. `isolatedDeclarations`). Return
    type annotations are per-function judgement calls.
*   Keep `|null`/`|undefined` out of type aliases; add them at the use
    site and handle absence near its source. Either value may denote
    absence — match the API's convention.
*   Spell simple arrays `T[]`/`readonly T[]`; reserve `Array<T>` for
    complex element types. Prefer `Map`/`Set` over dict objects and
    index signatures; label index-signature keys meaningfully.
*   Use the simplest type construct that works. Reach for mapped or
    conditional types only when explicit interfaces cannot express the
    type; a construct whose return type depends only on generics should be
    spelled out at the call site.

### Naming

*   `UpperCamelCase` for classes, interfaces, types, enums, decorators,
    type parameters, and TSX components. `lowerCamelCase` for variables,
    parameters, functions, methods, properties, and module aliases.
    `CONSTANT_CASE` only for module-level, static, and enum constants.
*   Name descriptively; do not delete letters (`customerId`, not
    `cstmrId`), stack acronyms (`loadHttpUrl`, not `loadHTTPURL`), or mark
    interfaces `I`-prefixed. No leading/trailing underscores except a
    leading `_` on an unused parameter, and no `$` outside framework
    conventions (e.g. `$` suffix for `Observable`s).

### Literals, classes, and comments

*   Single-quote strings (double quotes only to avoid escaping a quote);
    template literals over concatenation; no backslash line continuations.
    Use `0x`/`0o`/`0b` prefixes, never a bare leading zero. Coerce with
    `String()`/`Boolean()`/`Number()` and check for `NaN`; never unary
    `+str` or `parseFloat`, and `parseInt` only with radix plus validation.
    Never coerce enums to boolean — compare explicitly.
*   Mark never-reassigned fields `readonly`; prefer parameter properties in
    constructors; initialize fields at declaration when they do not depend
    on constructor parameters. Keep constructor-only state as local
    variables. Getters must be pure; skip pass-through accessors. Avoid
    arrow-function properties except stable event handlers that must be
    uninstalled. Always call constructors with parentheses: `new Foo()`.
*   `/** JSDoc */` documents the API; `//` comments explain implementation.
    Document every top-level export; start method docs with a third-person
    verb phrase ("Formats ..."). Add `@param`/`@return` only when they add
    information — never redundant type tags in TypeScript. Write
    multi-line implementation comments as consecutive `//` lines. Mark
    deprecated APIs with `@deprecated` plus fix directions.
*   When the guide is silent, match the file, then the directory. New files
    follow this skill outright, and style-only reformatting stays out of
    unrelated changes.

## Reference Files

*   `typescript-javascript-style-guide.md` (repository root) — the
    authoritative JS/TS style guide this skill distills. Read the relevant
    section before deviating from a rule here.
*   `README.md` (repository root) — repo-wide code review standard:
    correctness before style, finding format and severity, test evidence.
