---
name: rust-style
description: Write and review Rust in this repository's style, distilled from rust-style-guide.md and README.md section 14. Use for Rust code, .rs files, Cargo crates, Rust review, and Rust refactor tasks.
---

# Rust Style

Write and review idiomatic Rust that follows Google's Rust Style Guide as
adopted by this repo, together with README.md section 14. Readability and
maintainability outrank writeability; prefer the standard library and
rustfmt over personal taste, and distinguish library code (rules binding)
from application code (rules are a strong recommendation).

## When to use this skill

*   Writing new Rust in `.rs` files or a Cargo crate.
*   Reviewing, refactoring, or debugging Rust code.
*   Adding a crate, module, trait, error type, or public API.
*   Deciding on ownership, visibility, error handling, or `unsafe`.

## When not to use this skill

*   Non-Rust languages: use that language's skill and guide instead.
*   Formatting-only tasks with no semantic change: run the checks in
    Workflow and stop.
*   Chromium-, Fuchsia-, or Android-specific build rules marked `[chrome]`
    or `[Fuchsia]` in the guide; follow the target codebase's own rules
    there.

## Prerequisites

*   Stable Rust toolchain with `rustc`, `cargo`, `rustfmt`, and `clippy`.
    Check with `rustc --version && cargo --version`.
*   A Cargo project (`Cargo.toml`) or a single `.rs` file compilable with
    `rustc`.
*   No unstable features unless the codebase explicitly requires them.

## Workflow

1.  Establish the contract first: who calls this code, is it a library or
    an application, and what must hold on valid, invalid, and missing
    input? See README.md sections 2-3.
2.  Shape ownership before writing bodies: one owner per value, borrows
    for reading, `&str` and `&[T]` for immutable inputs, narrow `pub`
    visibility, and valid state enforced by types and constructors.
3.  Write the code, then run the repo checks and fix every failure:

    ```bash
    cargo fmt --check
    cargo clippy --all-targets --all-features -- -D warnings
    cargo test
    ```

    For a single file without Cargo, use `rustfmt --edition 2021 --check
    <file>.rs`, `rustc --edition 2021 <file>.rs`, and `rustc --edition
    2021 --test <file>.rs` for its unit tests. A passing check is
    supporting evidence, not complete verification.
4.  Review ownership, borrowing, lifetimes, visibility, feature gates,
    error propagation, trait bounds, and every `unsafe` block. Confirm
    callers actually uphold documented safety invariants.
5.  Add or update tests for the intended behavior, the bug being fixed,
    and boundary and negative cases. Assert on observable effects, not
    only `is_ok()`.

## Examples

A complete, runnable module showing the target style: borrowed inputs, a
newtype, private fields with accessors, a domain error type with
`Display` and `Error::source`, pattern matching instead of `unwrap`, and
`expect` only where an invariant is proven.

```rust
//! Minimal example of the Rust style in this skill: borrowed inputs, a
//! newtype, named fields, a domain error type, and no `unwrap` on
//! recoverable failures.

use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

/// Unique identifier for a [`User`].
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct UserId(u64);

impl UserId {
    /// Creates a `UserId` from its underlying value.
    #[must_use]
    pub const fn new(value: u64) -> Self {
        Self(value)
    }
}

/// A user record. Fields stay private; access them through methods.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct User {
    id: UserId,
    name: String,
}

impl User {
    /// Creates a user. Returns [`ParseUserError::EmptyName`] if `name`
    /// is empty or all whitespace.
    pub fn new(id: UserId, name: String) -> Result<Self, ParseUserError> {
        if name.trim().is_empty() {
            return Err(ParseUserError::EmptyName);
        }
        Ok(Self { id, name })
    }

    /// Returns this user's identifier.
    #[must_use]
    pub fn id(&self) -> UserId {
        self.id
    }

    /// Returns this user's name.
    #[must_use]
    pub fn name(&self) -> &str {
        &self.name
    }
}

/// Errors returned when parsing a [`User`].
#[derive(Debug)]
pub enum ParseUserError {
    /// The input had no `:` separator.
    MissingSeparator,
    /// The name field was empty or all whitespace.
    EmptyName,
    /// The id field was not a valid `u64`.
    InvalidId(ParseIntError),
}

impl fmt::Display for ParseUserError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::MissingSeparator => write!(f, "expected `<id>:<name>`"),
            Self::EmptyName => write!(f, "user name must not be empty"),
            Self::InvalidId(source) => write!(f, "invalid user id: {source}"),
        }
    }
}

impl Error for ParseUserError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            Self::MissingSeparator | Self::EmptyName => None,
            Self::InvalidId(source) => Some(source),
        }
    }
}

/// Parses `"<id>:<name>"` (for example, `"7:Ada Lovelace"`) into a [`User`].
pub fn parse_user(input: &str) -> Result<User, ParseUserError> {
    let Some((id_text, name)) = input.split_once(':') else {
        return Err(ParseUserError::MissingSeparator);
    };
    let id_value: u64 = id_text.parse().map_err(ParseUserError::InvalidId)?;
    User::new(UserId::new(id_value), name.to_owned())
}

/// Returns the user with `id` from `users`, if present.
#[must_use]
pub fn find_by_id(users: &[User], id: UserId) -> Option<&User> {
    users.iter().find(|user| user.id() == id)
}

fn main() -> Result<(), Box<dyn Error>> {
    let users = vec![parse_user("7:Ada Lovelace")?, parse_user("3:Grace Hopper")?];
    match find_by_id(&users, UserId::new(7)) {
        Some(user) => println!("found: {}", user.name()),
        None => println!("no such user"),
    }
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::{find_by_id, parse_user, UserId};

    #[test]
    fn parses_and_finds_a_user() {
        let users = vec![parse_user("7:Ada Lovelace").expect("test input is well-formed")];
        let found = find_by_id(&users, UserId::new(7)).expect("user 7 was just parsed");
        assert_eq!(found.name(), "Ada Lovelace");
    }
}
```

## Common pitfalls

❌ **Don't** use `clone()`, `Rc`, or `Arc<Mutex<_>>` to bypass a poorly
designed ownership model. ✅ **Do** redesign ownership and borrow; clone
or share only when the alternative is genuinely unreasonable.

❌ **Don't** call `unwrap()` on routine recoverable failures, or in new
library code generally. ✅ **Do** return `Option` for obvious simple
failures, `Result` with a domain error type when the caller needs to
distinguish causes, and propagate with `?`.

❌ **Don't** use bare `unwrap()` where a panic is truly needed.
✅ **Do** use `expect` with a message documenting the proven invariant,
and pattern-match (`if let`, `let ... else`) instead of check-then-unwrap.

❌ **Don't** write `unsafe` to evade the borrow checker.
✅ **Do** use `unsafe` only when no safe equivalent exists, isolate it in
a safe abstraction, and add a `SAFETY:` comment with the technical
justification.

❌ **Don't** make everything `pub`, or accept `&String`, `&Vec<T>`, or
`&Box<T>` for read-only input. ✅ **Do** keep visibility narrow and accept
`&str`, `&[T]`, and `Option<&T>`.

❌ **Don't** return `String` errors or one opaque error for every failure.
✅ **Do** define explicit domain error enums, preserve the cause via
`Error::source`, and add context at useful boundaries.

❌ **Don't** build long iterator combinator chains, or pass a bare `bool`
whose meaning is unclear. ✅ **Do** use a plain `for` loop when clearer,
and prefer a small `enum` parameter over `bool`.

❌ **Don't** add glob imports, preludes, or code in non-leaf modules.
✅ **Do** import explicitly, one module per `use`, name leaf files after
their primary item, and keep module bodies to declarations and re-exports.

## Best practices

*   Let rustfmt decide formatting; use `#[rustfmt::skip]` only for manual
    alignment or generated code, never for personal taste.
*   Prefer unique ownership and borrowing over `Rc` and `Arc`, and borrows
    over deep copies.
*   Enforce valid state with types: newtypes for semantic units, named
    fields over tuples, constructors that validate.
*   Keep `pub` narrow; mark publicly exposed enums and all-public structs
    `#[non_exhaustive]`, and pure or critical returns `#[must_use]`.
*   Implement standard traits (`From`, `FromStr`, `Default`, `Eq`, `Hash`)
    instead of look-alike custom methods; prefer `#[derive]` over manual
    impls; pair `len()` with `is_empty()`.
*   Define a trait only for generics, `impl Trait`/`dyn Trait`, or an extension
    trait; otherwise use an inherent impl, added when needed.
*   Prefer generics over `dyn Trait` in library APIs unless code size
    matters; prefer functions and types over macros, then `macro_rules!`.
*   Document public APIs with `///` (items) and `//!` (modules): purpose,
    errors, panics on malformed input, and `unsafe` invariants. Name
    methods per std conventions (`as_`/`to_`/`into_`, `foo`/`foo_mut`/
    `take_foo`/`set_foo`, `new`/`try_new`), and avoid abbreviations.
*   Treat `#[doc(hidden)]` items you do not own as private; do not run
    code before `main()`; do not call `catch_unwind` in first-party code.
*   Never reach inside a poisoned mutex; handle or propagate the poison.

## Reference files

*   `rust-style-guide.md` (repo root) - The authoritative Rust style
    guide this skill distills. Read it in full before writing library
    APIs or when a rule here seems to conflict with a codebase rule.
*   `README.md` (repo root), especially section 14 - The repo-wide code
    review standard; it adopts Google's Rust Style Guide plus the
    official Rust style and API guidelines as the default reference.
*   Official references: [Rust Style Guide](https://doc.rust-lang.org/style-guide/),
    [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), and
    [Google's Rust Style Guide](https://google.github.io/styleguide/rustguide.html).
