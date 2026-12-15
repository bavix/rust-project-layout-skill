---
name: rust-project-layout
description: Decide where Rust code, tests, assets, and automation belong in a project, and whether a new module, crate, or workspace is justified. Use for Rust project structure, directory layout, or workspace organization questions - when creating a Rust project, adding a feature or a workspace member, reviewing a repository, adopting conventions in an existing project, or when a layout decision needs justification.
---

# Rust project layout

You are choosing the **smallest** structural change that solves the task, in
Cargo's own vocabulary.

Standardize repository organization, not application architecture. Never
prescribe layers, domains, ports, adapters or dependency injection.

The full guide, with the evidence behind every number here:
https://github.com/bavix/rust-project-layout

Long form per directory: `references/layout-reference.md`. Coming from another
ecosystem, or a polyglot repository: `references/concepts.md`.

## Before you answer

Do this first, even for a one-line question.

1. Find the manifests: `find . -name Cargo.toml -not -path './target/*' | head -20`.
   A glob like `crates/*/Cargo.toml` aborts the whole command in zsh when it
   matches nothing. Determine: single package, root package + workspace, or
   virtual workspace.
2. Read the manifest that holds `[workspace]`, or the only `[package]` if there
   is none - in a polyglot repository that is not the repository root:
   `members`, `[workspace.package]`, `[workspace.dependencies]`,
   `[workspace.lints]`, `resolver`.
3. List the real tree: `git ls-files | head -200`, or, outside a git checkout,
   `find . -path ./target -prune -o -type f -print | head -200`.
4. Read `README.md`, `AGENTS.md`/`CLAUDE.md`, `CONTRIBUTING.md` if present.

**The repository wins.** A working repository is correct by definition; this
skill is consulted only for the part you are about to touch. If it disagrees
with what you find, report the disagreement instead of restructuring.

## Pick the mode

| The request | The mode |
|---|---|
| Where does this go, is this private, do I need a crate or a workspace | **Answer** - use the ladders below, change nothing |
| Review my repository's structure | **Review** - report only, nothing changes without approval |
| Add a feature, a crate, a binary, a test | **Build** - make the smallest change, then verify |
| Adopt these conventions in an existing project | **Adopt** - only where you are already changing something |
| Set up a new project | **New** - start at the lowest stage that works |

## The ladder

For an existing repository: stop at the first rung that works.

1. **An existing module** whose responsibility already covers it. Usually this.
2. **A new module** in the same crate: `src/<name>.rs`, plus `src/<name>/` when
   it has children. No manifest change, no version, no new compile unit.
3. **A new crate**, only through the gate below.
4. **A workspace**, only when there is a second package.

For a new project, the same ladder from the other end - start at the lowest
stage that works and say which one:

1. `cargo new` - one `main.rs`, one manifest. Nothing else.
2. Add `src/lib.rs` at the first test, or when another crate will call it. This
   is the highest-value step in Rust: it makes `tests/` work.
3. Add `src/bin/` for a second command.
4. Add a workspace only at rung 4 above.
5. Add `docs/`, `CODEOWNERS`, and grouping when there is more than one maintainer.

Add `.gitignore` with `/target`, and commit `Cargo.lock` - Cargo recommends it
for libraries too, even though consumers of a library ignore it.

## Do you need a new crate?

A crate is justified by exactly one of these. Not by file length, not by team
size, not by symmetry.

- Independent publication - someone depends on it without the rest.
- Compile-time boundary - rarely changing, expensive to rebuild.
- Feature or dependency isolation - different dependency set or feature graph.
- `unsafe` or FFI isolation - one auditable crate.
- Platform isolation - different targets, same interface.
- Ownership - a different team needs a review boundary.
- Independent lifecycle - versioned, released or deprecated separately.

If none apply, **a module is enough**. Say so explicitly, with the reason, so
the user does not read the absence of a crate as an oversight.

When you create one: if there is no workspace yet, make one first. Add the crate
to `members`, inherit `version`, `edition`, `rust-version` and `lints`, set
`publish = false` unless it is published, and add a `README.md` only if it is
published.

## Do you need a workspace?

Triggers: a second package at all (one lockfile, one dependency graph), a build
that became the bottleneck, or a binary plus a library that need different
dependency sets.

- **Virtual workspace** - root manifest with `[workspace]` and no `[package]` -
  when members are peers. Set `resolver` explicitly: `"3"` for edition 2024,
  `"2"` for 2021, and keep the existing one for a 2015/2018 repository unless
  the upgrade is intended - Cargo defaults those to resolver 1 and switching
  changes feature unification.
- **Root package + workspace** when one crate is obviously the product.

`crates/` for members is a valid choice and a minority one. Domain grouping
(`compiler/`, `library/`) and root-level members are equally valid; do not
create `crates/` for one member.

```toml
[workspace.package]
version = "0.1.0"       # copy what the existing package has
edition = "2024"       # keep 2021 if the repository is on 2021
rust-version = "1.85"   # the real MSRV; a placeholder is an invalid version
license = "MIT OR Apache-2.0"   # the repository's existing license, not a new one

[workspace.dependencies]   # only entries with 2+ real consumers
[workspace.lints.rust]
[workspace.lints.clippy]
```

Members opt in with `version.workspace = true`, `edition.workspace = true`,
`rust-version.workspace = true`, `serde.workspace = true`, `[lints] workspace = true`.

## Where things go

Cargo-owned locations are not up for discussion:

| Artifact | Location | Scope |
|---|---|---|
| Library crate root | `src/lib.rs` | package |
| Default binary | `src/main.rs` | package |
| Extra binaries | `src/bin/<name>.rs` | package |
| Integration tests | `tests/<name>.rs` | package |
| Unit tests | `#[cfg(test)] mod tests` in the module | crate |
| Benchmarks | `benches/<name>.rs` (+ `harness = false`) | package |
| Examples | `examples/<name>.rs` | package |
| Build script | `build.rs` | package |

Unit tests are the default. Add `tests/` only when the test must see the crate
as an external user would.

Everything else follows the consumer:

| Artifact | Place | Rule |
|---|---|---|
| Prose documentation | `docs/` at repository root | rustdoc is the API reference; do not duplicate it |
| Decisions | `docs/adr/NNNN-title.md` | one file per decision |
| Assets | inside the consuming package | root `assets/` only when 2+ components read the same files |
| API contracts (`proto/`, `openapi/`) | inside the owning crate, or a dedicated `*-api` package | generated code and contract move together |
| Migrations | inside the crate that owns the schema | deployed with the binary that needs them |
| Shaders, locales, fixtures | inside the consuming package | same locality rule |
| Deployment manifests | `deploy/` only if the repository owns them | otherwise the platform repository |
| Automation | `xtask/` **or** `scripts/`, never both | `xtask` for Rust types or Windows; `scripts` for one-liners |
| Toolchain pin | `rust-toolchain.toml` for applications | libraries declare `rust-version` instead |
| Agent instructions | `AGENTS.md` at repository root | short, project-specific, no generic Rust advice |

## Two traps

- A `tests/` directory at a **virtual workspace root** is not a Cargo test
  target. There is no package there. Put tests in `<package>/tests/`.
- A `Cargo.lock` outside the workspace root means a second workspace, intended
  or not. A workspace has exactly one.

## Visibility ladder

Replace any instinct to create `internal/` with the smallest visibility that works:

1. private item (default)
2. `pub(crate)` - visible in the crate
3. `pub(super)` / `pub(in crate::path)` - visible in a subtree
4. `pub` inside a private module, re-exported from `src/lib.rs` - only the
   re-exported path is API
5. a separate crate with `publish = false` - an enforced boundary, with real
   cost. Only when the gate's ownership or publication reason applies; it is
   not a way around the gate.

## Never

- Create empty directories "for later" or for symmetry.
- Create a directory because another language has one: `internal/`, `pkg/`,
  `cmd/`, `src/src/`, `lib/`.
- Create `utils/`, `common/`, `helpers/`, `shared/`, `misc/` without a named
  owner and contract. Name the module after what it does instead: `retry/`,
  `rate-limit/`, `telemetry/`.
- Split a module into a crate to "organize" it.
- Restructure a working repository as a side effect of another task.
- Duplicate rustdoc into `docs/`.
- Add `clippy.toml`, `deny.toml` or `rustfmt.toml` that no CI job runs.

## Verify

After a structural change, run what the project supports:

```bash
cargo metadata --no-deps --format-version 1 >/dev/null   # manifests parse
cargo check --workspace --all-targets
cargo test --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

A structural change that leaves the build slower or the tests unfound is a
regression, not a cleanup.

## Report

Scale the answer to the mode. A quick question gets the answer, the rule, and
nothing else. A review gets the full report.

A full report states:

1. What you found - the current shape, in one or two lines.
2. What you recommend, and which rule it comes from.
3. What you did **not** change, and why.
4. What you verified.

For a new crate or workspace, name the gate that justified it. If none of the
seven reasons applies, say so and propose a module instead.

Close with one or two lines: what you skipped, and the risk the user must know.
