# Contributing

Thanks for looking. rustnarok-client is in beta, and issues and pull requests are welcome. Contributions are taken
under the same terms as the project, MIT OR Apache-2.0; you keep the copyright of what you write.

## Working with an AI agent

Most of this repository is worked with a coding agent (Claude Code, Codex, OpenCode, Cursor, …), and that is fine.
Point the agent at [AGENTS.md](AGENTS.md) and `.claude/skills/rustnarok-dev/SKILL.md` before it edits, give it a
server and game data to check against, and hold it to the same bar as a person: a contribution the agent can't verify
is a draft, not a fix.

## Before you start

- Open an issue (or pick an [open one](https://github.com/kindraywind/rustnarok-client/issues)) for anything bigger than a
  small fix, so we can agree on it first.
- **Never commit game data**: no `.grf`, nothing extracted from one, no screenshots of the game. Fact tables written by
  hand (`effects.txt`, `status_icons.txt`, `packet_lengths.txt`) are code. CI and review will turn such files down.
- Protocol facts come from [rathena](https://github.com/rathena/rathena)'s source.

## Building and checking

You need a nightly Rust (`rust-toolchain.toml` pins it) and, to play, your own official `data.grf`. See the
[README](README.md#-quick-start).

```bash
cargo fmt --check
cargo clippy --release --all-targets -- -D warnings
cargo test --release
```

Tests that read `data.grf` skip themselves when it is missing, as in CI. `.claude/skills/rustnarok-dev/verify.sh` runs
the same checks locally. [AGENTS.md](AGENTS.md) maps the code and says how to add a packet or a window.

## Pull requests

- Keep one change to a pull request, and say what changed, why, and how you checked it.
- `cargo fmt` (160 columns) and `clippy -D warnings` stay clean, and the tests you touch pass. A PR that can't say
  which commands passed is not ready for review.
- Look at visible changes in the running client, with a `scenarios/` file and `visual.py check`; commit no screenshot,
  put the sheets in the PR.
- `ponytail:` comments mark deliberate shortcuts, with what would replace them.
- No `todo!()` or stub left in the path the change runs, unless the PR says a part is later work.
- If an AI agent wrote the change, say so, and name what you checked yourself.
