# AGENTS.md

- Each skill lives at `skills/<name>/SKILL.md`, one level deep.
- This repository holds no copies of other people's skills. Do not vendor superpowers, pstack, or any other upstream skill here.
- `skills/bb-kickoff/SKILL.md` is the source of the routing rules and the safety boundary. `README.md` restates them in shorter words for people. When you change either, change both, and keep the rule numbers, their order, and their routes identical.
- The install commands table must be identical in `skills/bb-kickoff/SKILL.md` and `README.md`.
- Each skill has its own version. Bump `metadata.version` in the `SKILL.md` of each skill you changed, and add a `CHANGELOG.md` entry headed with the skill name and version, as in `## bb-kickoff 0.2.9`.
- `README.md` describes what `skills/bb-done-check/SKILL.md` checks and reports. When the skill changes that, update the README too.

## Checking a change

Use cheap, deterministic checks only:

- Read the changed Markdown files and `git diff`.
- Check that rule numbers, order, and routes match between `SKILL.md` and `README.md`, and that the install tables are identical.
- Check that internal links point to files that exist.
- Run `git diff --check`.

This repository has no automated routing tests. Do not add a test suite, and do not run routing prompts through a model to check a change.
