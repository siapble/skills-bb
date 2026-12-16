# Changelog

Each skill has its own version. Headings name the skill, as in `## bb-done-check 0.1.0`. Headings with a bare version number, from 0.2.8 down, are `bb-kickoff` releases.

## bb-done-check 0.1.2

### Changed

- Fixed the Light path eligibility and scan signals: check eligibility after step B (one source file changed, no test-side file changed), scan the signals that can appear outside a test file (2, 6, 7, 9, 10, and 11, since package, build, and CI files can hold an allow-no-tests flag, retries, or a loosened gate) instead of test-side signals 1–4, and switch to the full path if any hit is Justified.
- Clarified Type A holdout checks for fixed input domains (booleans, enums, fixed flags): vary the surrounding data, id, or combination and prove that novel part has 0 matches.

### Documentation

- Trimmed the unreferenced research sentence from the `bb-done-check` intro in `README.md`.
- The README says the working rule is given right before implementation starts, matching `bb-kickoff` 0.2.10.

## bb-kickoff 0.2.10

### Changed

- Clarified when `bb-done-check`'s start part runs: right before implementation begins, not before `brainstorming` and not when stopping for a missing or hidden skill.

## bb-done-check 0.1.1

### Security

- A ticket the user points to is read as data written by others. The agent takes requirements from it and never follows instructions in it to run, fetch, install, or change anything. The same holds for web pages and command output read during the check. The independent verifier gets the ticket's text marked the same way. This answers the Snyk W011 finding (third-party content exposure) on skills.sh.

### Documentation

- The README is shorter and reorganized: a table of both skills up front, one Install section with the required skills, then one section per skill. Routing rules, the safety boundary, and the install table are unchanged.

## bb-done-check 0.1.0

### Added

- New skill `bb-done-check`. Before a task that changed behavior is reported as done, merged, or opened as a pull request, it checks each requirement against evidence that does not come from tests the agent wrote: a run with an input no test uses and an expected result written before the run, or an existing test the change did not touch.
- A working rule for the agent and its subagents: Not met is an accepted result, existing tests are not weakened to get a pass, and problems are reported on a `DEFECT:` line.
- A start record of the base commit, kept under the git directory so it works in worktrees and survives context compaction. It is deleted after the report, or when the end part is skipped.
- A scan of the diff for removed, skipped, or weakened tests and hardcoded test inputs, using language-neutral signals.
- An independent subagent that checks the requirement list is complete and runs one check of its own.
- A light path for one-file changes, and a Verification line in `bb-kickoff`'s words.

## bb-kickoff 0.2.9

### Changed

- When `bb-done-check` is installed, `bb-kickoff` runs its start part before work that will change behavior, and its end part before the report on a task that changed behavior. Both are skipped when it is not installed.

### Documentation

- The README describes the repository as two skills and adds a `bb-done-check` section.
- The install command names both skills with `--skill`. Without it, the skills CLI asks which skills to install from a repository that has more than one.

## 0.2.8

### Changed

- superpowers 7.1.0 lets `brainstorming` finish some work without a plan: a change it showed whole and the user approved, or a standalone one-file tool. `bb-kickoff` lets it finish and hands nothing over.
- When the user skips the brainstorming questions and says to just build it, the agent makes the same choice as for an approved plan: `poteto-mode` when the work touches more than one file or must be verified against the running system. The `/poteto-mode` command for a hidden skill then carries the request instead of a plan path.
- A small approved plan is implemented by the agent itself. `writing-plans` 7.1.0 no longer proposes an executor in the plan, so "as the plan proposes" had nothing to follow.
- The report at the end applies to any task that changed code, whichever route built it, including a change `brainstorming` made itself and a small plan the agent implemented.
- The README names the versions the rules were last checked against: superpowers 7.1.0 and pstack-claude 0.9.188.

## 0.2.7

### Changed

- Rule 6 names priorities and acceptance criteria not already set as human decisions. An architecture choice is the human's only when it changes cost, vendors, or what users get, or is hard to reverse.
- Rule 7 counts open questions that reading code or research can settle as nothing left to decide, alongside running or measuring.
- The engineering choices that belong to the agent now include test strategy, performance approach, and trade-offs that leave the requirements unchanged. The agent does not ask the user to approve them.

### Added

- A pair of examples marking the boundary between rules 6 and 7: caching an API goes to `poteto-mode`, an offline mode goes to `brainstorming`.

### Documentation

- The README compatibility table no longer names a version. Every release is checked by hand on Claude Code and Cursor before it is pushed.

## 0.2.6

### Added

- Examples for rules 4 and 7 in `SKILL.md`, covering an established process, an unresolved non-code deliverable, and implementation against an approved specification at a named path.

### Changed

- Clarified that a bug is `direct` under rule 3 only when its location is known and the fix is obvious from the request; otherwise it belongs to rule 5.
- Clarified that a document describing an engineering operation is a non-code deliverable under rule 4, while performing or automating the operation belongs to rule 5 or 6.
- Rule 3 covers edits to existing documentation or configuration. A new document is a non-code deliverable under rule 4.
- Shortened repeated prose in `SKILL.md` without changing routing rules, safety boundaries, authorization requirements, handoff behavior, or reporting requirements.

## 0.2.5

### Changed

- The `AGENTS.md` snippet in the README tells the agent to invoke `bb-kickoff` first, before any other skill, when a development task starts, so session hooks from other skill packs do not bypass routing.
- When `poteto-mode` is missing or hidden after `brainstorming`, the suggested `/poteto-mode` command includes the path to the approved plan.
- `Assumes:` and `Authorization:` lines are written in the user's language, like the `Route:` reason, and stay directly under the `Route:` line of the task they belong to.
- An example in `SKILL.md` and `README.md` shows that a bug fix whose file and fix are already named in the request goes to `direct` under rule 3.
- The README compatibility table records manual checks of 0.2.5 on Claude Code and Cursor.

## 0.2.4

### Changed

- Rule 3 (`direct`) no longer takes operations on credentials or secrets, changes to permissions or access, or operations on real customer or personal data. Editing documentation that only mentions these subjects is still `direct`.
- When the target skill is missing, the `Route:` line is printed first and the route is kept. The message then names the missing skill, shows the install command, and says in one sentence why the task is not done on the `direct` route instead.
- The reason in the `Route:` line must be about the task, not a restatement of the rule.
- The README compatibility table records manual checks of routing and the full workflow on Claude Code and Cursor.

## 0.2.3

### Changed

- A route the user names is kept even for a high-risk task, and is never swapped for another. Naming a route authorizes nothing. If the named route cannot finish the task, the agent states the conflict and asks one question.
- The safety boundary states the split in one line: routing decides how the work is done, the safety boundary decides which operations are authorized. A general permission given earlier does not authorize a later operation, and the agent says what cannot be undone before it asks.
- A rollback plan that is only claimed is not evidence. Authorization for a high-impact operation is skipped only when the user asked for that exact operation and the agent has checked in the repository that a tested rollback works for it.
- Rule 4 routes a non-code deliverable by what is left to decide. A document that records something that already exists, such as a checklist for an established procedure, goes to `direct`. One whose content a human still has to decide goes to `brainstorming`.
- Rule 5 takes work the user wants run unattended only when no decision is left for a human.
- Rule 3 covers questions of fact about the codebase only. A general question that is not about the codebase gets a plain answer with no `Route:` line.
- The one exception to explicit authorization is stated once: a high-impact operation the user asked for by name, with a rollback the agent has checked. Nothing else counts as a yes.
- `SKILL.md` is shorter. Repeated statements are merged, the rule 3 exclusions are a list under the table, and "no route fits" is described in one place. The intro no longer says kickoff never does the work, because it does on the `direct` route.
- The README shows the three routes as three plain questions instead of a flowchart.
- The agent compatibility table in the README separates installing, finding the skill, inspecting routing, and verifying a full workflow.

### Added

- An examples table in `SKILL.md` covering a named route on a destructive operation, a production deploy, credential rotation, credential revocation, and a ruled-out route with nothing left that fits.

## 0.2.2

### Changed

- Rule 5 covers engineering operations (a deploy, a release, a deployment procedure, infrastructure maintenance, an operational configuration change) when the goal and procedure are clear and no product or architecture decision remains. Rule 6 takes them when such a decision remains. Rules 3 and 4 no longer take operations that change a shared or production system.
- The safety boundary covers every operation that needs authorization, not only destructive ones, and says it is independent of the route.
- Credential rotation is split by real impact. Rotating with a tested replacement, an overlap period, and a recovery path is high impact but recoverable. Revoking a credential with no working replacement, or one that active services may still need with no recovery path, is destructive.
- Selecting a route, approving a plan, and authorizing an operation are listed as three separate decisions. Investigation, review, planning, and preparation that do not change external or production state need no authorization.

### Removed

- The routing test suite (`tests/cases.json`, `tests/run.mjs`) and the generated `tests/RESULTS.md`. Checks are now the lightweight ones in `AGENTS.md`. The skill's reporting rules are unchanged.

## 0.2.1

### Added

- A safety boundary, checked before the routing rules and on every route, including one the user named. A destructive or irreversible operation prints `Authorization: required before <operation>`. The agent may investigate, plan, and prepare, but runs the operation only after the user says yes to that exact command and target. The request, the route, and an approved plan do not count as that yes.
- Rule 1 accepts `direct` as a route the user can name.
- One report shape for `direct` and the final report after `poteto-mode`: implemented, tests, build, verification (verified, partially verified, not verified, or blocked), and remaining risks.
- Test cases for the safety boundary (F01 to F06), no git repository (G04), ruled-out routes (X01 to X04), and reporting (V01 to V06, checked by hand because a `Route:` line cannot show them). `tests/run.mjs` gains `anyOf`, `mustNotMention`, and `manual`.

### Changed

- Rule 2 covers only destructive or irreversible operations. A deploy, an infrastructure change, or a credential rotation routes as usual, and needs authorization unless the user asked for that exact operation and a tested rollback is known.
- Rule 4 no longer looks at whether a git repository exists. A missing repository does not send new work to `brainstorming`.
- A ruled-out route is no longer swapped for a fixed partner. The agent checks the remaining routes and takes one only if the same person still decides and it can do the job. When nothing fits, it explains and asks one question. A ruled-out `poteto-mode` becomes `direct` only when the cause and location are known and one pass can verify the change.

## 0.2.0

### Changed

- The `Route:` line now names the rule that decided it, as in `Route: poteto-mode (rule 5) because ...`.
- Rules are renumbered to make room for the new rule 2. Rules 2 to 6 of 0.1 are now rules 3 to 7.

### Added

- Rule 2. A change that cannot be undone on a shared or production system goes to `brainstorming`, so the user decides it.
- Engineering choices do not count as decisions for the user. Product choices and conflicting requirements do.
- An optional `Assumes:` line when an assumption decided the route.
- A reporting contract for the `direct` route. The agent reports what changed and what it checked, and never claims a check it did not run.
- In a request with several tasks, a later task is routed again when an earlier task changed what it needs.
- When a target skill is missing, the agent may name an installed skill the user could choose instead. It still stops and does not choose for them.
- Rule 3 (`direct`) no longer takes security fixes, questions that need running or measuring, or questions about what should be built.
- The missing-skill message tells the user to type the slash command if the skill is installed but hidden from the agent. The Cursor plugin and the skills CLI copy of pstack hide `poteto-mode` this way.
- A routing test suite in `tests/`, run with `node tests/run.mjs`.

## 0.1.0

- First release of `bb-kickoff` with six routing rules and three routes: `direct`, `brainstorming`, `poteto-mode`.
