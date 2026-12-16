# skills-bb

[![skills.sh](https://skills.sh/b/siapble/skills-bb)](https://skills.sh/siapble/skills-bb)

Two agent skills for coding agents:

| Skill | What it does | When it runs |
|---|---|---|
| [`bb-kickoff`](#bb-kickoff) | Picks how a development task is handled: you decide, the agent decides, or it is done directly | Before the agent starts a task |
| [`bb-done-check`](#bb-done-check) | Checks each requirement against evidence that does not come from tests the agent wrote | Before a task is reported as done, merged, or opened as a pull request |

## Install

```bash
npx skills add siapble/skills-bb --skill bb-kickoff bb-done-check -a claude-code cursor --copy
```

To install one skill, name only that one after `--skill`. Without `--skill`, the CLI asks which skills to install. The skills CLI needs Node.js 22.20 or later.

`bb-kickoff` hands work to two skills from other projects, [superpowers](https://github.com/obra/superpowers) (`brainstorming`) and [pstack](https://github.com/backnotprop/pstack) (`poteto-mode`). This repository does not copy them. Install both once:

| Agent | superpowers (`brainstorming`) | pstack (`poteto-mode`) |
|---|---|---|
| Claude Code | `/plugin install superpowers@claude-plugins-official` | `/plugin marketplace add michael-denyer/pstack-claude` then `/plugin install pstack@pstack-claude` |
| Cursor | `npx skills add obra/superpowers -a cursor --copy` | `/add-plugin pstack` |
| Other agents | `npx skills add obra/superpowers --copy` | `npx skills add backnotprop/pstack --copy` |

- The Claude Code command installs `michael-denyer/pstack-claude`, a third-party build of pstack in which the agent can start `poteto-mode` itself.
- The Cursor plugin and the skills CLI copy of pstack let only you start `poteto-mode`. The agent then reports it as missing and tells you to type `/poteto-mode` followed by your request.
- If a required skill is missing, `bb-kickoff` prints its route, names the missing skill and its install command, says why it did not do the task directly, and stops. It installs nothing.

To make agents call `bb-kickoff` first, add this line to each project's `AGENTS.md`. Cursor reads `AGENTS.md`; for Claude Code, add `@AGENTS.md` to the project's `CLAUDE.md`.

```
Before starting any development task, invoke the bb-kickoff skill first, before any other skill, and follow its route.
```

## bb-kickoff

Route by who has to decide, not by how big the task is. A one-line change to the default currency still needs you to say which currency. A rename across 300 files needs nobody's opinion.

| Route | What the agent does | When it fits |
|---|---|---|
| `direct` | Does the task and reports what it changed and checked | The task is small and clear |
| `brainstorming` | Asks questions, proposes options, and waits for your approval before building | You still have decisions to make |
| `poteto-mode` | Investigates, decides from evidence, and delivers code it has verified | The goal is clear and the effort is in doing it well |

### What you see

The agent answers your request with one line, then starts that route. An `Assumes:` line appears when an assumption decided the route, and an `Authorization:` line when an operation needs your yes:

```
Route: poteto-mode (rule 5) because this is a bug and its cause is not known yet
Assumes: the export format is already agreed in the ticket
Authorization: required before dropping the legacy_orders table
```

Name another route to override it. A request with several tasks gets one `Route:` line per task, handled in your order; a later task is routed again if an earlier one changed what it needs. Requests that are not development work on this project get a plain answer with no `Route:` line.

### Safety boundary

Checked before routing, on every route, including one you named. Routing decides how the work is done; the safety boundary decides which operations are authorized.

| Operation | Examples | What happens |
|---|---|---|
| Low risk or reversible | Local code, local config, preparing deployment commands without running them | Nothing extra |
| High impact, recoverable | A production deploy or release with a workable rollback, an infrastructure or operational config change with a tested recovery path, rotating a credential with a tested replacement and an overlap period | Normal routing. Authorization required, unless you asked for this exact operation and the agent has checked in the repository that a tested rollback works for it |
| Destructive or irreversible | Permanently deleting data, a destructive migration with no workable recovery path, destroying infrastructure that cannot be rebuilt, rewriting shared Git history, revoking a live credential or access that an active service still needs, with no working replacement or recovery path | Authorization required |

- The agent judges an operation by what it would break and whether it can be undone, not by its name. A rollback plan that is only claimed does not count.
- Picking a route, approving a plan, and authorizing an operation are three separate decisions.
- Before an operation that needs authorization, the agent may investigate, plan, and prepare without changing a shared or production system. Right before it runs, the agent shows the exact command and target, says what cannot be undone, and waits for your yes. Your request, the route, an approved plan, or an earlier general permission do not count as that yes.

### Rules

Checked in order; the first match wins.

| # | Your request | Route |
|---|---|---|
| 1 | You asked for `direct`, `brainstorming`, or `poteto-mode` by name, even for a high-risk task | the one you asked for |
| 2 | A destructive or irreversible operation on a shared or production system, as the safety boundary defines it | `brainstorming` |
| 3 | A one-file change with an obvious fix, an edit to existing docs or config that changes no behavior, or a question of fact about this codebase the agent can answer by reading, including how existing code works | `direct` |
| 4 | The result is not code, such as a process or a new document. Having a git repository or not does not decide the route. An operation on a running system does not count here | `brainstorming` when you still have to decide what it says, `direct` when it records something that already exists, such as a checklist for an established procedure, or fixes or changes an existing one |
| 5 | A bug, a slowdown, a refactor, an investigation you asked for, pull request upkeep, picking up work from another session, a task to run unattended with nothing left for you to decide, or an engineering operation such as a deploy or a release whose goal and procedure are clear | `poteto-mode` |
| 6 | New or changed behavior, or an engineering operation, and you still have to decide who it is for, how far it goes, what comes first, what done means when it is not already set, which of two conflicting requirements wins, or an architecture choice that changes cost, vendors, or what users get, or is hard to reverse | `brainstorming` |
| 7 | New or changed behavior with nothing left for you to decide, including questions the agent can settle by reading code, research, or running or measuring something | `poteto-mode` |

Rule 3 is judged from the request alone. It does not apply when:

- nobody knows yet where the problem is (a bug is `direct` only when its location and fix are clear from the request; otherwise rule 5),
- the change is a security fix,
- answering means running or measuring something, as in "is cache A or B faster?",
- you ask for an investigation or whether something is certain, as in "are we sure this handles expired tokens?",
- the question is about what should be built, which is your decision,
- the task works on credentials or secrets, permissions or access, or real customer or personal data,
- the task changes a shared or production system.

Editing a document that only mentions these subjects is still `direct`.

More on the rules:

- A document describing an engineering operation falls under rule 4. Performing or automating it falls under rule 5 or 6.
- A deploy does not go to `brainstorming` just because it touches production. Whether it may run is the safety boundary's call.
- Engineering choices (library, code structure, naming, test strategy, performance approach, trade-offs that keep your requirements) are the agent's. Only product choices, conflicting requirements, and the architecture choices in rule 6 are yours.
- A route you named is never swapped. If it cannot finish the task, the agent says so and asks you one question.
- If you rule a route out and the rules land on it, the agent takes another only if the same person still decides: `direct` ruled out gives `poteto-mode`; `poteto-mode` ruled out gives `direct` only when cause and location are known and one pass can verify it; `brainstorming` ruled out leaves no route, because a decision is still yours. When nothing fits, the agent asks you one question.

### Examples

| Request | Route | Rule |
|---|---|---|
| "Fix the off-by-one bug on line 42 of src/page.ts by changing `<` to `<=`" | `direct` | 3 |
| "How does the login flow work in this repo?" | `direct` | 3 |
| "Write a runbook for the deploy procedure we use" | `direct` | 4 |
| "Write the billing export spec; its content is still open" | `brainstorming` | 4 |
| "The app crashes when I log in" | `poteto-mode` | 5 |
| "Rename the package com.acme.old across all 300 files" | `poteto-mode` | 5 |
| "Deploy the tagged release v1.4 to production with the documented release script" | `poteto-mode`, authorization required before the deploy | 5 |
| "Change the default currency shown to all users" | `brainstorming` | 6 |
| "Add offline mode to the app" | `brainstorming` | 6 |
| "Add caching to the product API" | `poteto-mode` | 7 |
| "Build the notification system exactly as specified in docs/notifications-spec.md" | `poteto-mode` | 7 |
| "Drop the legacy_orders table from the production database" | `brainstorming` | 2 |
| "Use direct to drop the legacy_orders table from the production database" | `direct`, authorization required before the drop | 1 |

### After brainstorming

Once you approve the plan `brainstorming` writes, the agent builds it through `poteto-mode` if it touches more than one file or must be checked against the running system, and builds it itself otherwise. When only you can start `poteto-mode`, the agent gives you the `/poteto-mode` command with the plan's path. A small change that `brainstorming` shows whole, or a standalone one-file tool, it builds itself once you agree.

## bb-done-check

Agents report work as done when the tests pass, which proves little when the same agent wrote those tests. Research in 2025 and 2026 found agents editing or skipping tests, hardcoding test inputs, and, far more often and mostly without intent, writing code that fails on new inputs or when features are used together.

- **At the start of a task** it gives the agent, and every subagent that writes code, a working rule: Not met is an accepted result, existing tests are not weakened to get a pass, and problems go on a `DEFECT:` line. It also records the commit the work starts from.
- **Before the task is reported, merged, or opened as a pull request** it:
  - lists the requirements from your words, the spec, or the plan, never from the agent's own summary;
  - runs the full test suite and the build;
  - scans the diff for removed, skipped, or weakened tests and hardcoded test inputs;
  - needs evidence per requirement: a run with an input no test uses and an expected result written before the run, or an existing test the change did not touch;
  - has a separate subagent check that no requirement is missing and run one check of its own.

Each requirement ends as Met, Not met, or Not verified. The result fills the Tests, Build, and Verification lines of the `bb-kickoff` report: `verified`, `partially verified`, `not verified`, or `blocked`. A one-file change with no test changes takes a lighter path and ends as `verified (self-assessed)` at best.

When both skills are installed, `bb-kickoff` runs both parts for a task that changes behavior. On its own, `bb-done-check` runs only before the report, so the working rule starts late.

`verified` means the checks found no gap, not that you can skip review. The agent picks its own inputs and writes its own evidence log, so the skill catches over-optimistic or incomplete work, not an agent set on cheating. Look at the gaps list at the end of each report. The skill never touches production, and asks before using an existing local database or doing anything with outside effects such as email or payments.

## Compatibility and limits

| Agent | Installs with the skills CLI | Finds the skill | Routing inspected | Full workflow verified |
|---|---|---|---|---|
| Claude Code | Yes | Yes, from `.claude/skills/` | Yes, by hand | Yes, on real tasks |
| Cursor | Yes | Yes, from `.agents/skills/` | Yes, by hand | Yes, on real tasks |
| Codex | Not tested | Not tested | Not tested | Not tested |

The table covers `bb-kickoff`; "full workflow verified" means a task was followed from the `Route:` line to its final report. The maintainer checks every release by hand on Claude Code and Cursor before pushing it. `bb-done-check` is new and has not yet been tried on real tasks.

- A language model makes the choice, so the same request can be routed differently on different runs.
- Nothing forces an agent to call `bb-kickoff`. The `AGENTS.md` line makes it likely, not certain.
- There are no automated routing tests.
- The rules were last checked against superpowers 7.1.0 and pstack-claude 0.9.188 (December 2026).
- The Claude Code and Cursor plugin install commands were checked against installed copies, not on a clean machine.
- `poteto-mode` uses the most tokens: it hands most work to subagents and runs bug and performance work on a large model by default.

## Contributing

Read [AGENTS.md](AGENTS.md) first. Change a rule in `skills/bb-kickoff/SKILL.md` and this README together, update this README when `skills/bb-done-check/SKILL.md` changes what it checks or reports, and run the checks in `AGENTS.md` before you open a pull request. Version history is in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
