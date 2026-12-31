# Runbook: question-rounds-orchestrate-follow-ups

Created: 2026-12-31 · Source: free-form description · Model: opus
Last step number: 8
Sequencing: Steps 2–7 also share skills/interaction-engine/SKILL.md or skills/orchestrate-mode/SKILL.md, so they keep list order even where Depends on: leaves them unordered.

## [x] 1. Implement task 341 — default the review flags of /task-implement steps in /runbook-create

Depends on: none

Context: none

```prompt
/task-implement 341 --review --rounds 2
```

Done: 2026-12-31, commit `ef634b4` (10 files, +197/-69). An invalid `Runbook review policy:` value stops /runbook-create with a one-line error, as the `Interaction policy:` line does.

## [x] 2. Implement task 342 — let a project turn orchestrate mode on by default

Depends on: none

Context: none

```prompt
/task-implement 342 --review --rounds 2
```

Done: 2026-12-31, commit `1db1939` (12 files, +157/-68). Also updated the interaction-engine, orchestrate-mode and setup-commands context files for the new line.

## [x] 3. Implement task 343 — keep orchestrate-mode's area handoffs in a git-ignored folder until /session-save

Depends on: 2

Context: none

```prompt
/task-implement 343 --review --rounds 2
```

Done: 2026-12-31, commit `c2f1ec1` (15 files, +287/-113). The pending-folder sweep is stated once in interaction-engine's `mode.md`; the mode-on confirmation line now ends with the pending handoff folder, which /session-save reads.

## [x] 4. Implement task 344 — add the question surface and the page round rules to interaction-engine

Depends on: 1, 2

Context: none

```prompt
/task-implement 344 --review
```

Done: 2026-12-31, commit `bc5cd9c` (9 files, +157/-39).

## [x] 5. Implement task 345 — make every interactive feature accept, strip and hand down --page / --chat

Depends on: 4

Context: none

```prompt
/task-implement 345 --review --rounds 2
```

Done: 2026-12-31, commit `7b5b224` (33 files, +177/-138). Wrong premise: orchestrate-mode and /quick-implement's area agents receive no policy, so neither gained a `--page` / `--chat` hand-down and orchestrate-mode was left unedited.

## [x] 6. Implement task 346 — add the project page protocol and its tabbed shell to interaction-engine

Depends on: 4

Context: none

```prompt
/task-implement 346 --review --rounds 2
```

Done: 2026-12-31, commit `53f7ed4` (8 files, +406/-22). Wrong premise: artifact database rules take no wildcard but `{self}`, so the answer/owner access split cannot be enforced; on the user's answer the layout stays `interviews/<id>/answers/…`, the database keeps default access, and `page.md` states a write convention instead.

## [ ] 7. Implement task 347 — add the questions view and the interview protocol to the project page

Depends on: 6

Context:
- 2026-12-31 (from step 6): the artifact database cannot enforce the task's access split (rule paths take no wildcard but `{self}`). Answers stay at `interviews/<id>/answers/r<n>-<question id>` under the platform's default access; `skills/interaction-engine/references/page.md` states the convention instead — an agent writes only to a page its user owns, and on any other page writes answers only. The questions view fills the slot the shell (`assets/page.html`) leaves for interview tabs.

```prompt
/task-implement 347 --review --rounds 2
```

## [ ] 8. Implement task 348 — update documentation for feature question-rounds

Depends on: 4, 5, 6, 7

Context:
- 2026-12-31 (from step 4): `.claude/context/setup-commands.md` still places the claude-md sections at /project-setup's GATHER 1n; task 344 moved them to 1o.
- 2026-12-31 (from step 5): orchestrate-mode and /quick-implement's area agents receive no policy, so they hand down no question surface either; the docs must not say they do.

```prompt
/task-implement 348
```

## Do not re-propose

- Splitting a step into separate implement and review steps: the user chose one `/task-implement <n> --review` step per task.
- Changing a step's review flags: the user set them — `--review` for implementation, `--review --rounds 2` for complex work, none for the documentation-only task 348. Task 341 changes /runbook-create's default for future runbooks; this runbook's flags stay as written.
