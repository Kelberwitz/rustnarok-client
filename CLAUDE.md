@AGENTS.md

# Claude Code

`AGENTS.md` above is the whole rulebook (and points to the skill `.claude/skills/rustnarok-dev/SKILL.md`): where the
code is, how an agent works here, and what "done" means. The points below are the ones agents get wrong here.

- Read `AGENTS.md` and `SKILL.md` before the first edit. Don't re-plan from the README alone.
- Work the whole ticket in one go; report at the end, not after each file. Ask only what only the user can answer.
- Never commit `.grf` files, extracted game data or screenshots; they are gitignored on purpose.
- Keep `cargo fmt` and `cargo clippy --release --all-targets -- -D warnings` clean, and run the tests your change
  touches. Say plainly what you ran and what failed.
- Protocol facts come from rathena's source (https://github.com/rathena/rathena), never from memory.
- `ponytail:` comments on every deliberate shortcut or estimate, with what would replace it.
- Don't push, open a PR or merge unless the user asked. Don't force-push or rewrite history without a word.
- This is the user's own project, not a contribution to someone else's: no upstream to keep in sync, their name on the
  commits.
