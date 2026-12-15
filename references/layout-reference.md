# Layout reference

The long form of `SKILL.md`. Every entry answers the same questions: what the
place is for, what Cargo does with it, when it should exist, when it should not,
and what the alternative is. The evidence behind the numbers is in
[`rust-project-layout`](https://github.com/bavix/rust-project-layout).

Scope labels used throughout:

- **repository** — the git repository root.
- **workspace** — the directory holding the root `Cargo.toml` with `[workspace]`.
- **package** — the directory holding a `Cargo.toml` with `[package]`.
- **crate** — the compilation unit produced from a package (one or more).

These are not interchangeable. `tests/` at a workspace root and `tests/` at a
package root are different things with the same name, and that confusion is the
single most common structural bug in Rust repositories.

## CORE

### `Cargo.toml`

The package manifest, or the workspace manifest.

A manifest with `[package]` describes a package. A manifest with `[workspace]`
describes a workspace. A manifest with both is a root package that is also the
workspace root. All three are legal and all three are in use.

Rule: a virtual workspace root does **not** carry `[package]`. If it does, the
root is a real crate and every member depends on it existing — that is a design
decision, not a formatting one.

### `Cargo.lock`

The resolved dependency graph.

**Commit it.** That is Cargo's own advice: "When in doubt, check `Cargo.lock` into
the version control system." It applies to binaries and to libraries now — the
old "libraries do not commit the lockfile" rule predates the current guidance, and
it costs a reproducible CI build to keep.

Two clarifications that are still true:

- A library's lockfile does not reach its consumers — their resolver ignores it.
  Committing it exists for your own CI, examples, and contributors, not for users.
- Ignore it in a repository that publishes crates and runs test matrices against
  minimum dependency versions, where a stale lockfile hides breakage. If you
  ignore it, ignore it deliberately and test both with and without it.

A workspace has exactly one lockfile, at the workspace root. Multiple lockfiles
means multiple workspaces, whether or not the topology says so.

### `src/`

Crate sources. `src/lib.rs` is the crate root of the library; `src/main.rs` is
the crate root of the default binary; `src/bin/<name>.rs` is the crate root of
an additional binary.

There is no `src/src/` and no `src/<language>/`. If you find yourself wanting a
`src/` inside a package that already has one, you want a module.

Module layout is a local style choice, not a layout convention. Two forms exist
and both are idiomatic:

```text
src/
├── parser.rs        # module parser
└── parser/
    ├── expr.rs      # parser::expr
    └── item.rs      # parser::item
```

```text
src/
└── parser/
    ├── mod.rs       # module parser
    ├── expr.rs
    └── item.rs
```

Prefer the first when the module has substantial contents, the second when the
directory itself is the module. Do not mix both forms for the same module.

### `tests/`

Integration tests. Each `.rs` file is a separate test binary that links the
crate as an external user would.

Scope: **package root**. Cargo discovers `<package>/tests/`. It does not discover
a `tests/` at a workspace root, because a virtual workspace root has no package
to test. In a workspace, put tests next to the crate:

```text
crates/
├── core/
│   ├── src/lib.rs
│   └── tests/public_api.rs     # tested by `cargo test -p core`
└── app/
    ├── src/main.rs
    └── tests/cli.rs
```

Shared test helpers go in `tests/common/mod.rs` and are included with
`mod common;` — a `tests/common.rs` file would be compiled as its own test
binary.

Most testing is inline, in `#[cfg(test)]` modules. That is a property of Rust,
not a gap — `tests/` is where you put the tests that must see the crate as an
outsider.

Integration-test *packages* — crates whose only purpose is to exercise several
components together — are a different thing and are sometimes collected in a
root `tests/` directory. If you do that, name it `tests-integration/` or
`xtask`-driven, so nobody expects `cargo test` to find it there. Such a
directory usually holds crates of its own, not test files Cargo would discover.

### `benches/`

Benchmark targets. Each file is a target; in practice a benchmark needs
`harness = false` in the manifest and a benchmark harness crate (criterion,
divan) or a hand-rolled timing loop.

Only create it when there is a benchmark. A `benches/` directory with no numbers
anyone trusts is worse than no directory.

Cargo recognizes `benches/` only. A `benchmarks/` directory runs nothing unless
each target is declared in the manifest.

### `examples/`

Example targets, built with `cargo build --examples` and run with
`cargo run --example <name>`. Each example must be a real, working program.

Examples are compiled in CI and break when the API changes. That is the point:
they are the cheapest integration test of your public interface, and the first
thing a new user reads.

Do not use `examples/` as a graveyard for scratch code. It is public-facing.

### `build.rs`

A build script, run before the crate is compiled.

Legitimate uses: generating bindings, compiling C, emitting `cargo:rerun-if-changed`,
setting `cfg` flags from the environment. Illegitimate uses: running tests,
linting, copying assets at deploy time, network calls. The build script runs on
every machine that builds the crate, including docs.rs and every downstream user.

If you need it, put it at the package root: `build.rs` is where Cargo looks by
default. A different path is possible with `build = "..."` in the manifest, and
`build = false` disables it, but both are rare enough to be a local choice.

## RECOMMENDED

### `README.md`

The entry point. For a repository: what the project is, how to build it, how to
run it, where to look next. For a package that will be published: the crate
documentation, because it becomes the crates.io page.

A workspace root README describes the workspace; each published crate has its
own.

### `LICENSE`

Required for anything public. Rust convention is dual `MIT OR Apache-2.0`, which
requires two files (`LICENSE-MIT`, `LICENSE-APACHE`) and `license = "MIT OR
Apache-2.0"` in the manifest. Any OSI license works; silence does not.

### `.github/`

CI workflows, issue and PR templates, `CODEOWNERS`, and dependabot
configuration. `CODEOWNERS` is the enforceable version of "this directory has an
owner", and it is the reason to think about directory boundaries and team
boundaries at the same time. GitHub reads it from `.github/`, the repository
root, or `docs/`.

Note that `.github/` is a GitHub convention, not a Rust one: it says more about
where Rust projects are hosted than about layout. GitLab users put it in `CODEOWNERS` or use approval
rules.

CI is the only thing that enforces the rest of this document: a `rustfmt.toml`,
an MSRV, a lint set or a `deny.toml` matter only if a job runs them. A reasonable
default set: `cargo test --workspace` on stable, `cargo check` on the declared
MSRV, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and
`cargo deny check` when `deny.toml` exists.

### `docs/`

Prose that is not API documentation.

- `docs/adr/` — architecture decision records: one file per decision, with
  context, options, choice, and consequences.
- `docs/` — architecture overviews, runbooks, benchmarks methodology, design
  notes.
- **Not** here: rustdoc. API documentation lives in the source as doc comments
  and is published by `cargo doc`. A `docs/` tree that duplicates rustdoc rots
  within one release.

A generated site (`website/`) is a build output of this directory. Keep the source here and gitignore the build.

### `rust-toolchain.toml`

Pins the toolchain for everyone who builds the repository:

```toml
[toolchain]
channel = "1.85"
components = ["rustfmt", "clippy"]
```

Use it for binaries and applications. For libraries, pinning the toolchain
conflicts with supporting an MSRV: anyone who wants to test on an older compiler
has to fight the file. Libraries express the same intent with
`rust-version = "1.85"` in the manifest and a CI matrix that tests the MSRV.

### `rustfmt.toml`, `clippy.toml`, `deny.toml`

Grouped by subject, not by level: `rustfmt.toml` is RECOMMENDED, the other two
are OPTIONAL. All three are common.

- `rustfmt.toml` (RECOMMENDED) — formatting. Prefer empty or near-empty: the
  default style is the shared style, and every option is a deviation a
  contributor has to learn.
- `clippy.toml` (OPTIONAL) — lint tuning: MSRV, disallowed methods, thresholds.
- `deny.toml` (OPTIONAL) — `cargo-deny`: banned crates, license allowlist,
  advisory ignoring, duplicate-version policy.

The rule that makes these worth having: **whatever is in the file must run in
CI.** A `clippy.toml` nobody enforces is a wish.

### Workspace tables

In the workspace root manifest:

- `[workspace.package]` — `version`, `edition`, `rust-version`, `license`,
  `repository`, `authors`. Members opt in with `version.workspace = true`.
- `[workspace.dependencies]` — one version per dependency for the whole
  workspace. Members opt in with `serde.workspace = true`. This is what prevents
  two crates drifting onto incompatible versions of the same crate.
- `[workspace.lints]` — one lint policy. Members opt in with
  `[lints] workspace = true`. Without it, every new member starts with
  `unsafe_code = "allow"` and nobody notices.

Also set `resolver` in the workspace root: `"2"` for edition 2021, `"3"` for
edition 2024. A virtual workspace does not inherit a resolver from anywhere.

If you split members into `libs/` and `crates/`: `libs/` holds crates with a
public API and a release (`publish = false` has no place there), and everything
else stays in `crates/` or in domain directories. A crate in `libs/` should be
one someone else could depend on without the rest of the repository.

## OPTIONAL

### `crates/`

A directory holding workspace members.

Use it when members are peers and no better grouping exists, or when the root is
otherwise busy (README, CI, docs, scripts, non-Rust directories). It is a
common choice, not the default: many repositories group members in domain
directories or keep them at the root.

Do not create it for one member: a workspace of `crates/app` and nothing
else is a directory that exists to hold a directory.

### `xtask/`

Repository automation written in Rust, invoked as `cargo xtask <task>`.

The setup is two files: a member crate named `xtask`, and an alias in
`.cargo/config.toml`:

```toml
[alias]
xtask = "run --package xtask --"
```

When it earns its place: the automation is longer than a page of shell, must work
on Windows, or needs to share types with the project. When it does not: one
`cargo test` line, or three commands a contributor can read in a README.

`scripts/` and `xtask/` solve the same problem. Pick one. A repository with both
has two places to look and no convention.

### `scripts/`

Shell scripts for CI glue, release helpers, and one-liners. Keep them small and
call them from CI, not from a hidden place in a contributor's muscle memory.

A `Makefile` or a `justfile` is the other common entry point. Keep one, and make every target call the same command CI runs - a Makefile
that disagrees with CI is a second, wrong source of truth.

Pick `scripts/` or `xtask/`, never both. Subject-specific neighbours are the
same idea with a narrower scope: `ci/`, `fuzz/`, `docker/`, `.githooks/`.

### `assets/`

Runtime data owned by a component: icons, fonts, templates, example inputs.

It belongs to the consuming package, not the repository root, unless several
components read the same files at the same time. A root `assets/` shared by one
crate is a directory that pretends to be a component.

For large binary assets, use git-lfs and document it in the README — a 2 GB
clone is a contribution barrier nobody discovers until it is too late.

### `vendor/`

Dependencies committed into the repository, for offline or audited builds.

Only with a reason. `.cargo/config.toml` source replacement must be configured
for it to be used, and the directory is otherwise dead weight.

### `fixtures/`, `testdata/`

Test inputs. Prefer them inside the package that tests with them
(`crates/parser/fixtures/`). A repository-root `fixtures/` is fine when the data
is genuinely shared, and painful when one crate's fixtures start appearing in
another crate's tests. The data usually lives next to its test.

## SPECIALIZED

These are domain conventions. They belong **inside the package that owns them**
and are not part of a universal tree.

| Domain | Where | Why there |
|---|---|---|
| API contracts | `proto/`, `openapi/`, `graphql/` inside the owning crate, or in a dedicated `*-proto` / `*-api` package | the generated code and the contract change together |
| Database | `migrations/` inside the crate that owns the schema | migrations are deployed with the binary that needs them |
| Graphics | `shaders/` inside the rendering crate | shaders are compiled with the code that binds them |
| GUI, games | `assets/` inside the app crate | assets are addressed by a specific loader in a specific component |
| Localization | `locales/` inside the UI crate | translations change with the UI |
| Embedded | `memory.x`, linker scripts at the package root | the linker looks there |
| Polyglot | the other language's tree at the root (`package.json`, `pyproject.toml`) with Rust in a subdirectory | each toolchain owns its own root |

A specialized convention that leaks into the universal tree is how a layout
document becomes a checklist. `proto/` at the root of a repository that has no
services is a directory that exists to look professional.

## What is deliberately absent

These appear in other languages' layout guides and have no place here:

| Absent | Why |
|---|---|
| `cmd/` | `src/bin/` is native and per-package. `cmd/` competes with it. |
| `internal/` | Rust has no path-based privacy. The ladder is `pub(crate)`, `pub(super)`, private module + `pub` re-export, separate crate with `publish = false`. |
| `pkg/` | The crate is the library. `pkg/` says "library" in a language where that is already the default. |
| `src/src/` | Cargo owns `src/`. |
| `deploy/`, `deployments/` | Platform repositories and GitOps. Not a Rust concern; 0/193 in the sample. |
| `configs/` | Application configuration is loaded at runtime from the environment or a file the deployment provides. If you ship a template, one file in `docs/` or next to the binary. |
| `tools/` | Either a workspace member (`xtask`, a codegen crate) or `scripts/`. A `tools/` directory of mixed binaries with no workspace membership is a build problem waiting to happen. |
| `utils/`, `common/`, `helpers/`, `shared/` | No owner, no contract, unbounded growth. |
