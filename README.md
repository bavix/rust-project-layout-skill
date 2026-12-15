# Rust Project Layout Skill

An agent skill for Rust project structure: where code, tests, assets and
automation belong, and whether a new module, crate or workspace is justified.

It is a procedure, not a tree. The agent inspects the repository first, keeps
what already works, and makes the smallest structural change that solves the
task.

The knowledge comes from
[`rust-project-layout`](https://github.com/bavix/rust-project-layout), the
layout reference this skill is derived from. This repository packages it for
agents.

Not an official Rust standard. Not maintained by the Rust team or any
foundation.

## Install

The skill is this repository's root directory: `SKILL.md` plus `references/`.
It is a plain [Agent Skills](https://agentskills.io) directory, so any client
that supports the format reads it.

| Client | Where to put it | Notes |
|---|---|---|
| OpenCode | `~/.config/opencode/skills/rust-project-layout/` | or `.opencode/skills/` inside a project |
| Claude Code | `~/.claude/skills/rust-project-layout/` | or `.claude/skills/` inside a project |
| Codex | `$CODEX_HOME/skills/rust-project-layout/` | `CODEX_HOME` defaults to `~/.codex` |
| Other | whatever directory the client documents | `SKILL.md` with `name` and `description` frontmatter is the whole requirement |

Clone once into the user-level directory:

```bash
git clone git@github.com:bavix/rust-project-layout-skill.git \
  ~/.claude/skills/rust-project-layout
```

Or vendor it into one project, so the whole team gets it:

```bash
git clone git@github.com:bavix/rust-project-layout-skill.git \
  .claude/skills/rust-project-layout
```

Keep the directory name `rust-project-layout`: it has to match the `name` in
the frontmatter. To update, `git pull` in that directory.

## Use

Ask the agent for a layout decision, or paste the task you are already doing:

> Where should the integration tests for the `payments` crate go?
> I am adding a second binary to this project - do I need a workspace?
> Review the structure of this repository before I open a PR.

The skill triggers on its own when a task involves creating a Rust project,
adding a feature or a workspace member, reviewing structure, or adopting
conventions in an existing repository.

You can also point an agent at it explicitly:

> Read ~/.config/opencode/skills/rust-project-layout/SKILL.md and follow it.

## Example

> I need a retry helper with exponential backoff that both crates will use.
> Where does it go?

A condensed answer, in the shape the skill prescribes:

```text
Found: virtual workspace, two members - crates/app (binary) and
crates/core (library). app already depends on core.

Recommend: a module in the existing library, crates/core/src/retry.rs,
not a new crate. Both crates link core, so no manifest changes.

Crate gate: none of the seven reasons applies - no separate
publication, dependency set, unsafe boundary, platform, owner or
lifecycle. A module is enough.

Not changed: workspace shape, both manifests, the other modules.

Verified: cargo metadata --no-deps parses.
```

## What is inside

| Path | Contents |
|---|---|
| `SKILL.md` | the procedure |
| `references/layout-reference.md` | one entry per directory, in long form |
| `references/concepts.md` | package vs crate vs module, and what does not transfer from Go, Java, Python, PHP, JS, C++, Dart or Zig |

`SKILL.md` is meant to be read first. The references are loaded only when a
decision needs the long form - that keeps the context small on every task.

## Style

Short rules, a ladder instead of a tree, an explicit "the repository wins"
escape hatch, and a report contract at the end, in the spirit of compact,
procedure-first skills like ponytail.

## License

MIT. See [LICENSE](LICENSE).
