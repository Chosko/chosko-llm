# Features: runbook-create

## Overview

Covers `commands/runbook-create.md`, the runbook author. The family hub:
[runbook-suite.md](./runbook-suite.md).

- `commands/runbook-create.md` — authors a runbook, or appends to one.
  `requires: skill:runbook-run` — it cites that skill's `runbook-schema.md` for
  the body/index shape rather than carrying a second copy. **The only assigner
  of ids**: a new runbook takes `Last runbook number: + 1` (never `max()`)
  BEFORE writing the body, writes it at `.claude/runbooks/<id>-<name>.md`, and
  advances the counter and appends the block (`File:` prefixed) in the same
  index write; an append assigns nothing. Refuses a new name that is taken OR
  whose first kebab segment is all digits (`2026-migration`), with one
  suggested alternative. `--append <id|name|id-name>` resolves by the schema's
  rule, then runs the migration check (reading `body-migration.md` on a hit)
  before gathering material — unless the target is `[RUNNING]`, which is
  appended to at its current `File:` path, never renamed; body always read and
  written at `File:`, staged by that path (both paths when it migrated). Also the
  only writer of a step's `Needs:` line (`agent` / `agent+human` / `human`,
  absent meaning `agent`) — a seventh from-scratch interview question, harvested
  in passing in conversation mode, and called out at the gate because whether
  the run can be left unattended is the one thing the titles cannot say. Also
  the only writer of the header `Execution policy:` line — written only when
  the user asks for an unattended runbook, never by default and never asked
  in either mode (absent means `attended`, as an absent `Needs:` means
  `agent`); the gate's `Policy:` line shows it only then. Also the only
  writer of the header `Parallelism: <N|max>` line — written directly after
  `Execution policy:`, on a new runbook only, on one of three signals: the
  user asks for a parallel runbook (by saying so or by naming a
  parallelism), the append's target already carries `Parallelism:` (whose
  new steps then take the duty below, the line itself untouched), or the
  project's `CLAUDE.md` carries a `Parallel policy:` line other than `off`
  and the user did not ask for a sequential runbook — never inferred from
  the shape of the work, never on an append (a sequential runbook becomes
  parallel through `/pipeline-revise`), absent meaning 1; the value the one
  the user named, else the policy line's, else `max` proposed at the gate;
  declared as `project-policy: line:Parallel policy=off|max`, so
  `check-setup.sh` holds `/project-setup` to offering it; and **never beside
  `Sequencing:`** — a *why* offered as a
  sequencing note is written as edges, said in one line, so a parallel
  runbook has no `Sequencing:` line. Under a parallelism above one
  `Depends on:` is the only ordering constraint, so the sequencing question
  is asked **exhaustively, pair by pair**: for every pair the author might
  order, an edge is written or the two are declared independent, nothing
  left to position (from-scratch: question 3 put pair by pair; conversation
  mode: settled edges harvested, open pairs put to the user in one batch
  with a recommended answer each — the one interview question that mode
  asks). The gate's step table then states that every step without an edge
  is independent of every step not reachable from it, naming the steps that
  may run at once, so approval approves the graph and not only the list. An
  append onto a runbook carrying `Parallelism:` authors the new steps' edges
  under the same duty against the existing steps included; an edge from an
  existing step to a new one has nowhere to go (existing `Depends on:` never
  rewritten) and is declined with one line. That parallel duty — the value,
  the exhaustive question, the gate statement — is
  `../skills/runbook-run/references/parallel-authoring.md` (beside
  `parallel-schema.md`, which it names), read before the interview on those
  three signals only; the command body carries the header row and the short
  § *A parallel runbook* hook naming them, so a project that never opts in
  and asks for no parallel runbook reads none of it. Never writes `[P]`
  or the two parking `Context:` bullets, which are the run's.
  Command not skill:
  one pass with a confirmation gate, no supporting files of its own. Two
  orthogonal axes — target (`<name>` new / `--append <id|name|id-name>` / bare `--append` =
  the runbook this session is running, which a step's subagent knows because the
  spawned prompt names it / no args = ask) and source (the conversation's MOST
  RECENT enumerated follow-up list, the default; or a free-form description via
  one batched interview). Append is a flag, not a `/runbook-append` command:
  interview, prompt rules and gate are identical, only the write target differs.
  Append rules: new steps take the next unused ids from the highest existing
  one; they go at the foot unless `--before <step>` / `--after <step>`
  (mutually exclusive, `--append` only, value a step **id** never a position;
  an unknown id is answered by listing the runbook's steps) writes them as one
  contiguous block at that position — id is not position, so the foot need
  not carry the highest id, and the gate's `Position:` line says where they
  land; existing steps NEVER edited, moved or renumbered, their `Depends on:`
  never rewritten, `Sequencing:` (optional, one line) and `Parallelism:` never touched, `[DONE]` → back to `[PENDING]`, `[FAILED]` stays
  `[FAILED]`, `[RUNNING]` appendable **only from the running session itself**.
  Enforces ten prompt-quality rules before writing (self-contained; names the
  document to read first or carries evidence inline; carries every decision that
  exists nowhere on disk **and nothing that already does** — which is why
  `/task-implement 134 --review` is a complete one-line prompt; states sequencing and
  why; states what must not be re-proposed; real slash commands in real argument
  form; **no path that will not exist at run time, in particular nothing under
  `docs/`**; one deliverable; never invokes `/runbook-run`; **rule 10** prefers
  two steps to one needing a nested spawn — a preference, not rule 9's
  rejection, because a skill that spawns internally cannot be split by an author
  who does not know it will, which is the case the spawn relay covers at run
  time — except a `/task-implement --review [--rounds N]` step, which stays one
  step so the reviewed task lands as one commit, the relay serving its
  reviewer), fixing failures and NAMING each fix in the report rather than silently.
  **REVIEW FLAGS** section: every `/task-implement <n>` step it writes (new,
  append, either mode, `/pipeline-revise` inserts) gets a shipped default —
  no flag on a documentation-only task (every `Files:` path under `README.md`,
  `docs/`, `.claude/domain/`, `.claude/context/`, `CLAUDE.md`), `--review --rounds 2`
  on one the author judges complex or error-prone (never asked), `--review`
  otherwise; never asked or shown at the gate; a flag the user or the follow-up
  list names wins for its step; the `CLAUDE.md` line `Runbook review policy:
  auto | off` (read in PHASE 2, absent = `auto`, `off` = no flag anywhere,
  any other value stops the run) is declared beside `Parallel policy` in
  `project-policy:` so `check-setup.sh` holds `/project-setup` to offering
  it; without the `task-review` skill no flag is written and the closing
  report says so in one line. Gate shows the proposed
  shape only — never the full prompts, which are a wall of text and are in the
  file a moment later. `Context:` is authored as `none`: decisions belong INSIDE
  the fenced prompt, which keeps it pasteable into a fresh session by hand.
  **Commits and pushes by default** (`Add runbook <name>` / `Append <n> steps
  to runbook <name>`, staging exactly the written paths); flags per
  `../../docs/authoring-guide.md` § Commit-and-push convention.

## Public API

- [runbook-suite.md](./runbook-suite.md) § Public API.

## Internal patterns

- [runbook-suite.md](./runbook-suite.md) § Internal patterns.

## Domain dependencies

- [runbook-suite.md](./runbook-suite.md) § Domain dependencies.

## Cross-references

- [runbook-suite.md](./runbook-suite.md) — the runbook suite's hub, and its
  family-wide cross-references.
- [runbook-run.md](./runbook-run.md) — the schema this command cites.

## When to read the source

- [runbook-suite.md](./runbook-suite.md) § When to read the source.
