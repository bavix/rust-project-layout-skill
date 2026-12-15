# Coming to Rust: concept mapping

Rust has three nouns that other languages collapse into one, and almost every
imported layout mistake is a confusion between them:

- A **package** is a `Cargo.toml` with `[package]`. It has a name, a version, and
  it is what crates.io publishes.
- A **crate** is a compilation unit. One package can produce a library crate, a
  binary crate, and any number of example, test, and bench crates. A binary
  cannot `use` another binary.
- A **module** is an item inside a crate. It has no manifest, no version, and no
  independent existence. It is the thing you reach for when another language
  would reach for a directory.

A **workspace** is a set of packages that share one `Cargo.lock`, one `target/`,
and, if they opt in, one set of version and lint policies. It is a build concept,
not an architectural one.

## The table

| Concept | Rust | Closest elsewhere | The difference that bites |
|---|---|---|---|
| Repository | repository | git repo | The root may not be a workspace root. In polyglot repositories it usually is not. |
| Workspace | `[workspace]` in a root manifest | .NET solution, npm/pnpm workspaces, Maven reactor | A Cargo workspace does not imply a shared version or a shared release. |
| Package | `Cargo.toml` + `[package]` | npm package, .NET project, Dart package, SPM package, Python distribution | One package can contain a library *and* binaries. |
| Crate | compilation unit | .NET assembly, Java jar | A crate is not a package. Counting crates means counting targets. |
| Module | `mod`, `pub mod` | Go package, Java package, Python module | No manifest, no version, no build cost of its own. |
| Library | `src/lib.rs` | Go package that is imported | It is a target, not a directory. `lib/` means nothing in Rust. |
| Binary | `src/main.rs`, `src/bin/*.rs` | `main` package in Go, executable target | Binaries live in the same package as the library they use. |
| Public API | `pub` items reachable from `src/lib.rs` | exported names | Visibility is checked at the crate boundary, per item. |
| Internal API | `pub(crate)`, `pub(super)`, private module + `pub` re-export | Go `internal/`, C# `internal` | There is no path-based rule. `internal/` is a name with no power. |
| Dependency | `[dependencies]`, `[dev-dependencies]` | imports, `using` | Dependencies are declared per package and resolved once per workspace. |
| Feature | Cargo feature | conditional compilation, build tags | Features unify across a graph; they are not a private switch. |
| Build script | `build.rs` | MSBuild target, CMake step | Runs for every consumer, including docs.rs. |
| Integration test | `tests/*.rs` in a package | test project, `tests/` folder | One file is one binary that links your crate as an outsider. |
| Unit test | `#[cfg(test)] mod tests` inside the module | inline tests | No separate file, no separate target. |
| Example | `examples/*.rs` | samples directory | Compiled in CI; must actually run. |
| Benchmark | `benches/*.rs` | benchmark project | Needs `harness = false` in practice. |
| Code generation | `build.rs`, or an `xtask` | pre-build script | Two different tools for two different jobs. |
| Platform code | `#[cfg(target_os)]` in place | `#ifdef`, platform folders | One crate compiles for many targets; directories per platform are rare. |
| Assets | package-local directory | `Resources/`, `assets/` | The consumer owns them; a root `assets/` is an undeclared dependency. |
| Language bindings | separate crate (`*-ffi`, `*-py`, `*-sys`) | JNI wrapper, C shim | Bindings are a crate because they have a different dependency set. |

## Habits that break

Each of these is a real pattern imported from a real ecosystem. None is stupid
in its original home; each is a downgrade in Rust.

### Go → Rust

- **`cmd/`** competes with `src/bin/`, which Cargo discovers with no manifest
  entry. Keep `src/bin/<name>.rs`.
- **`internal/`** promises compiler-enforced privacy that Rust does not have.
  The ladder is: private item → `pub(crate)` → `pub(super)` → `pub` inside a
  private module → separate crate with `publish = false`.
- **`pkg/`** names "library" in a language where a package *is* a library. There
  is nothing to separate from.
- **Package == directory of files in one flat namespace.** In Rust a module is a
  namespace inside one compilation unit; splitting it out costs a crate.
- What transfers well: the mental model of `tests/` as external, and the habit of
  keeping `main` thin.

### Java / Kotlin / C# → Rust

- **One project per class library.** Twelve projects for twelve types is the
  crate-per-module antipattern: twelve manifests, twelve versions, twelve
  documentation pages, twelve compile units.
- **Layer directories at the root** (`controllers/`, `services/`,
  `repositories/`) — these are architecture, and this project does not prescribe
  architecture. If your team uses them, put them inside the crate's `src/`.
- **Deep package hierarchies** (`com/company/product/module/sub`). Rust modules
  are `src/product/module/sub.rs`. The company prefix has no meaning.
- **Separate test project.** Rust integration tests are files in the package they
  test. A separate test *crate* exists only when the tests need a different
  dependency set or must link the binary.

### Python → Rust

- **`src/` layout inside `src/`.** A package's sources are already in `src/`.
- **A `lib/` directory.** `src/lib.rs` is a file, not a folder. `lib/` in Rust
  means nothing.
- **`__init__.py` re-exporting everything.** `pub use` is the equivalent and it
  should be deliberate: re-exporting the world makes the public API equal to the
  internal structure, and it freezes both.
- **One file per module with no boundary cost.** In Rust, files are modules; that
  part transfers. What does not transfer is the assumption that *packages* are
  cheap.

### JavaScript / TypeScript → Rust

- **`packages/*` with per-package lockfiles.** Cargo has one lockfile per
  workspace. Multiple `Cargo.lock` files means multiple workspaces.
- **Committing `dist/`, `build/`, `pkg/`.** Generated: `target/` is the only
  build output, and it is gitignored.
- **`node_modules`-style vendoring by default.** `vendor/` exists but is for
  offline and audited builds.
- **Workspaces as a publishing mechanism.** A Cargo workspace does not publish
  members together; each published crate is independent, unless you add tooling.

### PHP → Rust

- **Framework-shaped roots** (`app/`, `routes/`, `resources/`, `storage/`).
  Those are Laravel's, and they solve HTTP request handling, which is one crate's
  job here.
- **`services/` as a god directory.** Same failure as `utils/`: no owner, no
  contract.
- **Autoload conventions as a substitute for boundaries.** PSR-4 maps namespaces
  to directories; Rust maps modules to files and crates to packages. The
  directory is not the boundary.

### C / C++ → Rust

- **`include/` + `src/` split.** There are no headers. The interface is the
  `pub` surface, documented by rustdoc.
- **`#ifdef` per platform in separate files.** `#[cfg(...)]` inline is normal;
  per-platform crates are for per-platform *dependencies*.
- **Linking concerns leaking into layout.** One FFI crate at the edge
  (`*-sys`), not a parallel `ffi/` tree.

### Dart / Flutter / Swift → Rust

- **`lib/`** (Dart) and **`Sources/<Module>/`** (Swift). Neither transfers: the
  crate root is `src/lib.rs`, and module paths are relative to it.
- **A mobile app's shell as the repository root.** Xcode and Gradle own the app;
  Rust is a library linked in. Put the native projects beside `crates/`, not on
  top of them.

### Zig → Rust

- **`build.zig` as the source of truth.** Cargo fills that role; `build.rs` is
  per-package codegen, not a build graph.
- **Comptime-heavy module structure.** Not a layout question, but it changes what
  people expect `src/` to contain.

## What is not a problem

Three things newcomers worry about that do not need a convention:

- **Where the binary lives.** `src/main.rs`. If you have several, `src/bin/`.
- **Where a new feature's code goes.** Next to the code it serves, as a module.
  The document does not tell you which module; that is a design decision.
- **Whether you need a workspace.** Not yet. A single package with a library and
  a binary covers far more than most people expect.
