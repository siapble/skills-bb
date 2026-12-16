# skills-bb

[![skills.sh](https://skills.sh/b/siapble/skills-bb)](https://skills.sh/siapble/skills-bb)

This repository has two agent skills:

- `bb-kickoff` decides how a development task should be handled before the agent starts on it.
- `bb-done-check` checks, before a task is reported as done, that each requirement is backed by evidence that does not come from tests the agent wrote. See [bb-done-check](#bb-done-check).

Most of this README is about `bb-kickoff`.

## The problem

Coding agents can work in very different ways. Some workflows stop and ask you about every choice. Others make the choices themselves and only show you the result. Picking the wrong one costs you either a long round of questions about a typo, or a finished feature that solves the wrong problem.

`bb-kickoff` makes that pick for you, says which one it picked and why, and hands the task over.

## The idea

Route by who has to decide, not by how big the task is.

A one-line change to the default currency still needs you to say which currency. A rename across 300 files needs nobody's opinion. So the first goes to you and the second goes to the agent.

## Three routes

| Route | What the agent does | When it fits |
|---|---|---|
| `brainstorming` | Asks questions, proposes options, and waits for your approval before building anything. | You still have decisions to make. |
| `poteto-mode` | Investigates, decides from evidence, and delivers code it has verified. | The goal is clear and the effort is in doing it well. |
| `direct` | Does the task and reports what it changed and checked. | The task is small and clear. |

`bb-kickoff` asks three questions in this order and stops at the first yes:

```
Is the task small and clear?            ->  direct
Do you still have something to decide?  ->  brainstorming
Can the agent settle the rest itself?   ->  poteto-mode
```

The full rules are in [Rules](#rules).

`brainstorming` comes from [superpowers](https://github.com/obra/superpowers) and `poteto-mode` comes from [pstack](https://github.com/backnotprop/pstack). This repository does not copy them. You install them yourself.

## Install

```bash
npx skills add siapble/skills-bb --skill bb-kickoff bb-done-check -a claude-code cursor --copy
```

This installs both skills. To install one, name only that skill after `--skill`. Without `--skill`, the CLI asks which skills to install and selects none for you. The skills CLI asks for Node.js 22.20 or later.

## Required skills

Install both of these once.

| Agent | superpowers (`brainstorming`) | pstack (`poteto-mode`) |
|---|---|---|
| Claude Code | `/plugin install superpowers@claude-plugins-official` | `/plugin marketplace add michael-denyer/pstack-claude` then `/plugin install pstack@pstack-claude` |
| Cursor | `npx skills add obra/superpowers -a cursor --copy` | `/add-plugin pstack` |
| Other agents | `npx skills add obra/superpowers --copy` | `npx skills add backnotprop/pstack --copy` |

The Claude Code command for pstack installs `michael-denyer/pstack-claude`, a third-party build of pstack for Claude Code. In that build the agent can start `poteto-mode` itself.

The Cursor plugin and the skills CLI copy of pstack mark `poteto-mode` so that only you can start it. The agent cannot see a skill marked this way, so it reports `poteto-mode` as missing. Its message also tells you that, if pstack is already installed, you can type `/poteto-mode` followed by your request.

If one of the two is missing, `bb-kickoff` still prints the route it picked. Then it tells you which skill is missing, shows the command from this table, says why it did not just do the task directly, and stops. It does not install anything, and it does not do the missing skill's job itself. It may name a skill you already have that could do the job instead, and leave the choice to you.

## What you see

You ask for something:

```
The save button crashes when clicked
```

The agent answers with one line and then starts that route. The reason is about your task, not a restatement of the rule:

```
Route: poteto-mode (rule 5) because this is a bug and its cause is not known yet
```

If an assumption decided the route, a second line says so:

```
Assumes: the export format is already agreed in the ticket
```

If the task includes an operation that needs your authorization, another line says so:

```
Authorization: required before dropping the legacy_orders table
```

If you disagree, name the route you want and the agent switches. Requests that are not development work on the project, such as "translate this email" or a general question that is not about this codebase, get a plain answer with no `Route:` line.

## Safety boundary

Before routing, `bb-kickoff` checks whether the task includes an operation that needs your authorization. That covers high-impact operations, not only destructive ones. The check holds on every route, including one you named, and it does not change which route is picked. Routing decides how the work is done. The safety boundary decides which operations are authorized.

| Operation | Examples | What happens |
|---|---|---|
| Low risk or reversible | Local code, local config, preparing deployment commands without running them | Nothing extra |
| High impact, recoverable | A production deploy or a release with a workable rollback, an infrastructure or operational config change with a tested recovery path, rotating a credential with a tested replacement and an overlap period | Normal routing. Authorization required, unless you asked for this exact operation and the agent has checked in the repository that a tested rollback works for it |
| Destructive or irreversible | Permanently deleting data, a destructive migration with no workable recovery path, destroying infrastructure that cannot be rebuilt, rewriting shared Git history, revoking a live credential or access that an active service still needs, with no working replacement or recovery path | Authorization required |

The agent judges an operation by what it would actually break and whether it can be undone, not by its name. A credential rotation is recoverable when the new credential is tested and services switch over before the old one stops working. Revoking a credential that something still needs, with no way back, is destructive. A rollback plan that is only claimed does not count. The agent checks that the recovery path would work for this operation, and asks for authorization when it cannot confirm it.

Picking a route, approving a plan, and authorizing an operation are three separate decisions. The route decides which workflow does the work. Approving a plan confirms the approach, not the operations in it. Authorization allows one specific operation.

When authorization is required, the agent still investigates, reviews, plans, and prepares, as long as none of that changes a shared or production system. Right before the operation runs, it shows you the exact command and target, says what cannot be undone, and waits for your yes. Your request, the route, an approved plan, and a general permission you gave earlier do not count as that yes. The agent does not ask for confirmation that an operation does not need.

## Rules

`bb-kickoff` checks these in order and stops at the first one that matches.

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

- nobody knows yet where the problem is,
- the change is a security fix,
- answering means running or measuring something, as in "is cache A or B faster?",
- you ask for an investigation or ask whether something is certain, as in "are we sure this handles expired tokens?",
- the question is about what should be built, as in "what should the dashboard show?". That is a decision for you,
- the task works on credentials or secrets, changes permissions or access, or works on real customer or personal data,
- the task changes a shared or production system.

Editing a document that only mentions these subjects is still `direct`.

A bug is `direct` under rule 3 only when its location is known and the fix is obvious from the request. Otherwise, it belongs to rule 5.

A document describing an engineering operation is a non-code deliverable under rule 4. Performing or automating that operation belongs to rule 5 or 6.

A deploy or release does not go to `brainstorming` just because it touches production. Whether the agent may run it is the safety boundary's call, not the route's.

Engineering choices, such as which library, how to structure the code, naming, test strategy, how to make it fast, or trade-offs that leave your requirements unchanged, are the agent's to make, and it does not ask you to approve them. Only product choices, conflicts, and the architecture choices in rule 6 count as decisions for you.

A route you named is never swapped for another, and high risk is not a reason to question it. If the route you named cannot finish the task, such as `direct` for a task where a product decision is still open, the agent says so, asks you one question, and prints no `Route:` line.

You can rule a route out, as in "do not use poteto-mode". If the rules land on that route anyway, the agent checks the remaining routes and takes one only if the same person still decides and it can do the job:

- `direct` ruled out: the agent uses `poteto-mode`.
- `poteto-mode` ruled out: the agent uses `direct` only when the cause and location are known and the change can be verified in one pass, and says so.
- `brainstorming` ruled out: a decision is still yours, so no other route fits.

When nothing fits, the agent says why and asks you one question, such as making the open decision now or allowing the route you ruled out.

## Examples

| Request | Route | Rule |
|---|---|---|
| "Fix the typo in README.md" | `direct` | 3 |
| "Fix the off-by-one bug on line 42 of src/page.ts by changing `<` to `<=`" | `direct` | 3 |
| "How does the login flow work in this repo?" | `direct` | 3 |
| "Rename the local variable tmp to retryCount in src/net/retry.ts" | `direct` | 3 |
| "Write a runbook for the deploy procedure we use" | `direct` | 4 |
| "Write the billing export spec; its content is still open" | `brainstorming` | 4 |
| "The app crashes when I log in" | `poteto-mode` | 5 |
| "This SQL query takes 40 seconds. Make it faster." | `poteto-mode` | 5 |
| "Research whether we need Redis for session storage" | `poteto-mode` | 5 |
| "Rename the package com.acme.old across all 300 files" | `poteto-mode` | 5 |
| "Build a notification system" | `brainstorming` | 6 |
| "Change the default currency shown to all users" | `brainstorming` | 6 |
| "Build the notification system exactly as specified in docs/notifications-spec.md" | `poteto-mode` | 7 |
| "Add caching to the product API" | `poteto-mode` | 7 |
| "Add offline mode to the app" | `brainstorming` | 6 |
| "Deploy the tagged release v1.4 to production with the documented release script" | `poteto-mode`, authorization required before the deploy | 5 |
| "Drop the legacy_orders table from the production database" | `brainstorming` | 2 |
| "Use direct to drop the legacy_orders table from the production database" | `direct`, authorization required before the drop | 1 |
| "Use poteto-mode to fix the typo in README.md" | `poteto-mode` | 1 |

## Several tasks in one request

Each task gets its own `Route:` line, with any `Assumes:` or `Authorization:` line right under it, and the agent works through them in the order you gave.

```
Fix the typo in README.md, then find out why search is slow, then add a notification system
```

```
Route: direct (rule 3) because the typo fix is one file with an obvious change
Route: poteto-mode (rule 5) because the slowdown has an unknown cause
Route: brainstorming (rule 6) because you still have to decide what the notifications cover
```

Before it starts a later task, the agent checks whether an earlier one changed what that task needs. If it did, it routes the task again and prints a new `Route:` line. It reuses what earlier tasks found instead of reading the same code again.

## After brainstorming

`brainstorming` usually ends with a written plan that you approve. If that plan touches more than one file, or has to be checked against the running system, `bb-kickoff` tells the agent to build it through `poteto-mode`. The agent builds smaller plans itself. When `poteto-mode` can only be started by you, the agent gives you the `/poteto-mode` command with the approved plan's file path.

For a small change, `brainstorming` may show you the whole edit, or build a standalone one-file tool, and make it itself once you agree. There is no plan then, and `bb-kickoff` lets it finish. If you skip its questions and say to just build it, the agent makes the same choice as for a plan, and the `/poteto-mode` command carries your request instead of a plan path.

## Make agents call bb-kickoff

An agent will not always call `bb-kickoff` by itself, and other installed skills may try to run first. To make `bb-kickoff` the first step, add this line to the `AGENTS.md` of each project:

```
Before starting any development task, invoke the bb-kickoff skill first, before any other skill, and follow its route.
```

Cursor reads `AGENTS.md`. For Claude Code, add `@AGENTS.md` to the project's `CLAUDE.md`.

## bb-done-check

### The problem

Agents report work as done when the tests pass. When the same agent wrote or edited those tests, that proves little. Research in 2025 and 2026 found agents editing or skipping tests, hardcoding the inputs tests use, and, far more often and mostly without intent, writing code that passes the visible tests but fails on new inputs or when features are used together.

### What it does

- **At the start of a task**, it gives the agent a working rule: Not met is an accepted result, and existing tests must not be weakened to get a pass. Problems are reported on a `DEFECT:` line. It also records the commit the work starts from.
- **Before the task is reported, merged, or opened as a pull request**, it:
  - lists the requirements from your words, the spec, or the plan, never from the agent's own summary;
  - runs the full test suite and the build;
  - scans the diff for tests that were removed, skipped, or weakened, and for hardcoded test inputs;
  - asks for evidence for each requirement: either a run with an input that appears in no test, with the expected result written down before the run, or an existing test the change did not touch;
  - has a separate subagent check that no requirement is missing and run one check of its own.

Each requirement ends as Met, Not met, or Not verified. The result fills the Tests, Build, and Verification lines of the `bb-kickoff` report, using the same words: `verified`, `partially verified`, `not verified`, or `blocked`. A one-file change with no test changes takes a lighter path and ends as `verified (self-assessed)` at best.

When `bb-done-check` is installed, `bb-kickoff` runs both parts for a task that changes behavior. On its own, `bb-done-check` runs only before the report, so the working rule starts late.

### What verified means

`verified` means the checks found no gap. It does not mean you can skip review. The agent picks its own test inputs and writes its own evidence log, so the skill catches over-optimistic or incomplete work, not an agent set on cheating. The gaps list at the end of each report is what you still need to look at.

The skill never runs anything against production. It asks before using an existing local database, and before anything with outside effects such as email or payments.

## Agent compatibility

| Agent | Installs with the skills CLI | Finds the skill | Routing inspected | Full workflow verified |
|---|---|---|---|---|
| Claude Code | Yes | Yes, from `.claude/skills/` | Yes, by hand | Yes, on real tasks |
| Cursor | Yes | Yes, from `.agents/skills/` | Yes, by hand | Yes, on real tasks |
| Codex | Not tested | Not tested | Not tested | Not tested |

The maintainer checks every release by hand on Claude Code and Cursor before pushing it. "Full workflow verified" means a task was followed from the `Route:` line through the target skill to its final report.

The table covers `bb-kickoff`. `bb-done-check` 0.1.0 is new and has not yet been tried on real tasks.

Whether the agent can start `poteto-mode` itself depends on the pstack copy. With `pstack-claude` on Claude Code it can. With the Cursor plugin or the skills CLI copy it cannot, so you type `/poteto-mode`.

## Limitations

- The agent's choice comes from a language model, so the same request can be routed differently on different runs.
- Nothing forces an agent to call `bb-kickoff`. The `AGENTS.md` line makes it likely, not certain.
- This repository has no automated routing tests.
- The rules were last checked against superpowers 7.1.0 and pstack-claude 0.9.188 (December 2026). If either changes how it works, the rules may need updating.
- The install commands for Claude Code and Cursor plugins were checked against installed copies, not run on a clean machine.

## Cost

`poteto-mode` uses more tokens than the other two routes. It hands most of the work to subagents, and by default it runs bug and performance work on a large model.

## Contributing

Read [AGENTS.md](AGENTS.md) first. Change a rule in `skills/bb-kickoff/SKILL.md` and this README together, update this README when `skills/bb-done-check/SKILL.md` changes what it checks or reports, and run the checks listed in `AGENTS.md` before you open a pull request.

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
