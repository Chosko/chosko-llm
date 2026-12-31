# Tasks

Last task number: 348

---

## 323. Trim the git-commit-style policy to one short form and ban the Claude trailer lines

Status: [DONE]
Target: claude
Files: claude-md/git-commit-style.md, VERSION, CHANGELOG.md, README.md, docs/reference.md, .claude/context/claude-md-hook-statusline.md
Preconditions: none

---

## 324. `/context-update`: split oversized context files automatically and suggest `/context-convert` for large flat layers

Status: [DONE]
Target: claude
Files: skills/context-update/SKILL.md, skills/context-update/nested.md, VERSION, CHANGELOG.md, .claude/domain/context-workflow.md, .claude/context/
Preconditions: none

---

## 325. Add the worktree protocol to task-engine and wire its consumers

Status: [DONE]
Target: claude
Files: skills/task-engine/references/worktree.md, skills/task-engine/SKILL.md, skills/task-engine/references/commit.md, skills/task-engine/references/parking.md, skills/runbook-run/SKILL.md, VERSION, CHANGELOG.md
Preconditions: none
Feature: worktree-isolation

---

## 326. Sweep finished units' worktrees in /task-clean and /runbook-clean

Status: [DONE]
Target: claude
Files: skills/task-clean/SKILL.md, commands/runbook-clean.md, VERSION, CHANGELOG.md
Preconditions: 325
Feature: worktree-isolation

---

## 327. Show in-flight units from the worktree list in the statusline and the dashboard

Status: [DONE]
Target: claude
Files: statusline/pipeline-statusline.sh, skills/pipeline-dashboard/scripts/generate.sh, VERSION, CHANGELOG.md
Preconditions: 325
Feature: worktree-isolation

---

## 328. Update documentation for feature `worktree-isolation`

Status: [DONE]
Target: claude
Files: README.md, docs/reference.md, .claude/context/task-engine.md, .claude/context/task-backlog.md, .claude/context/runbook-pruners.md, .claude/context/claude-md-hook-statusline.md, .claude/context/pipeline-dashboard.md, .claude/context/features.md, .claude/context/INDEX.md, .claude/domain/task-workflow.md
Preconditions: 325, 326, 327
Feature: worktree-isolation

---

## 329. Add --parallel <N|max> to /task-implement with the scheduler, barriers and landing

Status: [DONE]
Target: claude
Files: skills/task-implement/SKILL.md, skills/task-implement/delegated-runs.md, skills/task-engine/references/resolution.md, skills/pipeline-engine/references/routing.md, VERSION, CHANGELOG.md
Preconditions: 325
Feature: parallel-task-runs

---

## 330. Add the Files: overlap rule and the Parallel-safe files marker

Status: [DONE]
Target: claude
Files: skills/task-implement/SKILL.md, skills/task-implement/delegated-runs.md, CLAUDE.md, VERSION, CHANGELOG.md
Preconditions: 329
Feature: parallel-task-runs

---

## 331. Update documentation for feature `parallel-task-runs`

Status: [DONE]
Target: claude
Files: README.md, docs/reference.md, docs/cli-help.txt, .claude/context/task-implement.md, .claude/context/task-implement-delegation.md, .claude/context/task-engine.md, .claude/context/features.md, .claude/context/INDEX.md, .claude/domain/task-workflow.md
Preconditions: 329, 330
Feature: parallel-task-runs

---

## 332. Add Parallelism: to the runbook schema and the worktree rules to the subagent contract

Status: [DONE]
Target: claude
Files: skills/runbook-run/references/runbook-schema.md, skills/runbook-run/references/subagent-contract.md, skills/runbook-run/SKILL.md, VERSION, CHANGELOG.md
Preconditions: 325
Feature: parallel-runbooks

---

## 333. Add --parallel <N|max> and graph scheduling to /runbook-run

Status: [DONE]
Target: claude
Files: skills/runbook-run/SKILL.md, skills/pipeline-engine/references/routing.md, VERSION, CHANGELOG.md
Preconditions: 332
Feature: parallel-runbooks

---

## 334. Author parallel runbooks in /runbook-create

Status: [DONE]
Target: claude
Files: commands/runbook-create.md, skills/pipeline-engine/references/routing.md, VERSION, CHANGELOG.md
Preconditions: 332
Feature: parallel-runbooks

---

## 335. Read parallel runbooks in /runbook-describe and lint them in /pipeline-check

Status: [DONE]
Target: claude
Files: commands/runbook-describe.md, skills/pipeline-engine/references/lint.md, skills/pipeline-engine/SKILL.md, commands/pipeline-check.md, VERSION, CHANGELOG.md
Preconditions: 332
Feature: parallel-runbooks

---

## 336. Update documentation for feature `parallel-runbooks`

Status: [DONE]
Target: claude
Files: README.md, docs/reference.md, docs/cli-help.txt, .claude/context/runbook-suite.md, .claude/context/runbook-run.md, .claude/context/runbook-run-loop.md, .claude/context/runbook-run-contracts.md, .claude/context/runbook-create.md, .claude/context/runbook-readers.md, .claude/context/pipeline-readers.md, .claude/context/features.md, .claude/context/INDEX.md
Preconditions: 332, 333, 334, 335
Feature: parallel-runbooks

---

## 337. Settle the park branch push inside a worktree

Status: [DONE]
Target: claude
Files: skills/task-engine/references/parking.md, skills/task-engine/references/worktree.md, skills/task-engine/SKILL.md, .claude/domain/features/worktree-isolation.md, VERSION, CHANGELOG.md
Preconditions: none

---

## 338. Define the scheduler's in-flight set as the units this run spawned

Status: [DONE]
Target: claude
Files: skills/task-implement/delegated-runs.md, skills/task-implement/SKILL.md, .claude/domain/features/parallel-task-runs.md, VERSION, CHANGELOG.md
Preconditions: none

---

## 339. Carry the park-branch exception in the subagent contract's remote rule

Status: [DONE]
Target: claude
Files: skills/runbook-run/references/subagent-contract.md, skills/runbook-run/SKILL.md, VERSION, CHANGELOG.md
Preconditions: none
Feature: parallel-runbooks

---

## 340. Update documentation for feature `parallel-runbooks`

Status: [DONE]
Target: claude
Files: docs/reference.md, .claude/context/runbook-run-contracts.md, .claude/context/INDEX.md
Preconditions: 339
Feature: parallel-runbooks

---

## 341. Default the review flags of `/task-implement` steps in `/runbook-create`

Status: [MISSING]
Target: claude
Files: commands/runbook-create.md, commands/project-setup.md, .claude/domain/features/runbook-suite.md, .claude/context/runbook-create.md, .claude/context/setup-commands.md, docs/reference.md, README.md, VERSION, CHANGELOG.md
Preconditions: none

---

## 342. Let a project turn orchestrate mode on by default with a CLAUDE.md line

Status: [MISSING]
Target: claude
Files: skills/interaction-engine/references/mode.md, skills/interaction-engine/SKILL.md, skills/orchestrate-mode/SKILL.md, skills/orchestrate-mode/brief.md, commands/project-setup.md, .claude/domain/features/orchestrate-mode.md, VERSION, CHANGELOG.md
Preconditions: none

---

## 343. Keep orchestrate-mode's area handoffs in a git-ignored folder per conversation until `/session-save` snapshots them

Status: [MISSING]
Target: claude
Files: skills/orchestrate-mode/SKILL.md, skills/orchestrate-mode/handoff.md, skills/orchestrate-mode/brief.md, skills/orchestrate-mode/tracked-pending.md, skills/interaction-engine/references/mode.md, skills/interaction-engine/SKILL.md, commands/session-save.md, commands/session-resume.md, commands/session-list.md, commands/session-describe.md, .claude/domain/features/orchestrate-mode.md, .claude/domain/features/session-continuity.md, .claude/domain/features/session-readers.md, VERSION, CHANGELOG.md
Preconditions: 342

---

## 344. Add the question surface and the page round rules to `interaction-engine`

Status: [MISSING]
Target: claude
Files: skills/interaction-engine/references/policy.md, skills/interaction-engine/references/messages.md, skills/interaction-engine/references/gates.md, skills/interaction-engine/SKILL.md, commands/project-setup.md, .claude/domain/features/question-rounds.md, VERSION, CHANGELOG.md
Preconditions: 341, 342
Feature: question-rounds

---

## 345. Make every interactive feature accept, strip and hand down `--page` / `--chat`

Status: [MISSING]
Target: claude
Files: commands/domain-setup.md, commands/pipeline-check.md, commands/project-setup.md, commands/refactor-codebase.md, commands/refactor-tests.md, commands/runbook-clean.md, commands/runbook-create.md, commands/runbook-prune.md, commands/session-save.md, commands/task-add.md, commands/task-setup.md, skills/architect/SKILL.md, skills/context-build/SKILL.md, skills/context-convert/SKILL.md, skills/context-update/SKILL.md, skills/doc-consolidate/SKILL.md, skills/follow-ups-resolve/SKILL.md, skills/objective-run/SKILL.md, skills/orchestrate-mode/SKILL.md, skills/pipeline-revise/SKILL.md, skills/product-design/SKILL.md, skills/product-roadmap/SKILL.md, skills/production-plan/SKILL.md, skills/quick-implement/SKILL.md, skills/runbook-run/SKILL.md, skills/task-clean/SKILL.md, skills/task-implement/SKILL.md, skills/task-implement/delegated-runs.md, skills/task-iterate/SKILL.md, VERSION, CHANGELOG.md
Preconditions: 344
Feature: question-rounds

---

## 346. Add the project page protocol and its tabbed shell to `interaction-engine`

Status: [MISSING]
Target: claude
Files: skills/interaction-engine/references/page.md, skills/interaction-engine/assets/page.html, skills/interaction-engine/SKILL.md, .claude/domain/features/question-rounds.md, VERSION, CHANGELOG.md
Preconditions: 344
Feature: question-rounds

---

## 347. Add the questions view and the interview protocol to the project page

Status: [MISSING]
Target: claude
Files: skills/interaction-engine/references/interview.md, skills/interaction-engine/assets/page.html, skills/interaction-engine/references/page.md, skills/interaction-engine/SKILL.md, .claude/domain/features/question-rounds.md, VERSION, CHANGELOG.md
Preconditions: 346
Feature: question-rounds

---

## 348. Update documentation for feature `question-rounds`

Status: [MISSING]
Target: claude
Files: README.md, docs/reference.md, .claude/context/interaction-engine.md, .claude/context/setup-commands.md, .claude/context/features.md, .claude/context/runbook-run-loop.md, .claude/context/task-implement-delegation.md, .claude/context/INDEX.md
Preconditions: 344, 345, 346, 347
Feature: question-rounds

---
