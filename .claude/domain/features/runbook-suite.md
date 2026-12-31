# Runbooks

A new asset kind and the seven shipped artifacts that author, execute, read and
prune it. A **runbook** is an ordered list of self-contained prompts, each
written to be executed by a fresh agent that has none of the conversation the
prompts came out of. `/runbook-run` walks one top to bottom, spawning one
subagent per step, relaying that subagent's questions to the user and the
user's answers back to the same subagent — under the default `attended`
execution policy; under `unattended` the step that asked is parked and the
run goes on, per [unattended-parking](./unattended-parking.md) — recording
what each step actually did,
and committing after every step. Spawning one subagent per step is the default
mode; the one opt-in exception, executing the steps in the orchestrating
session, is [runbook-inline](./runbook-inline.md).

## Purpose

On 2026-08-24 a hand-written file listed seven follow-up prompts produced by an
`/architect` run. A session then executed them by hand: paste a prompt into a
fresh subagent, carry its questions back to the user, tick the step with a note
recording the commit sha and the decisions taken, commit, and fold the facts
learned into the prompts still to come. It worked far better than running the
same seven prompts in one long session, for three reasons worth naming:

- **Each step got a clean context.** No accumulated half-decisions, no drift
  from step 1's framing into step 6.
- **Every step's outcome was written down at the moment it was known** — the
  commit sha, the divergences from the plan, the premises that turned out to be
  wrong. Step 4's prompt was corrected by what step 1 discovered.
- **The user stayed in one question stream.** Steps ran one at a time, so
  clarifications arrived in order and in context.

The loop is mechanical and was performed by hand seven times. That is the case
for shipping it.

The second half of the case is subtler and lives in the authoring side. The hard
part of a runbook is not the file format; it is that a prompt written inside a
rich conversation reads as complete and is not. It leans on decisions made an
hour ago and written down nowhere, on a document everyone present had already
read, and on shared knowledge of which options were already rejected. Handed to
a fresh agent, that prompt produces confident work against the wrong premise.
The reference file survived seven fresh sessions because each prompt named the
document to read first, carried the decisions that existed nowhere on disk, said
what must not be re-proposed, and stated its own place in the order and why.
Those properties are a checklist, not natural output, and the one moment to
apply it is while the conversation that produced the material is still open.

## Scope and non-goals

In scope: the asset kind (store, body schema, step markers, status vocabulary,
index block), the execution protocol, the authoring rules including incremental
appends, the read and prune commands, the auto-triggering suggestion, and the
two reference files the suite shares.

Deliberately out:

- **Parallel execution.** Steps run one at a time, always, even where the
  runbook declares them independent. Two reasons, both sufficient: the user gets
  one question stream rather than interleaved clarifications from three agents,
  and two agents writing `Done:` lines into the same runbook race on the same
  file. Independence is recorded in `Depends on:` because it documents the real
  constraint and permits the selection bounds (`--from` / `--to` / `--only`),
  not because anything runs at once.
- **The orchestrator doing any of the work itself.** It edits exactly two files
  — the runbook and the index. Every other change in the tree is made by a
  subagent. An orchestrator that starts patching things is one that has lost
  track of what it delegated. The spawn relay does not widen this: the
  orchestrator spawns a child on a caller's behalf, but it reads neither the
  request file nor the result file, so no part of that work passes through it.
  Reading a child's report would be both the token cost the relay exists to
  avoid and one step from reviewing work it delegated. The one carve-out is at
  run end: the closing report's *Follow-ups* group reads the step subagents'
  result reports the orchestrator already holds, because agents routinely
  name their own follow-ups there and that report is its only window onto
  the step. It opens no file to do it, and by then there is no work left to
  review.
- **Coupling to any upstream skill.** Nothing here knows about `/architect`,
  `/product-design` or `/product-roadmap`, and none of them reference this
  suite. A runbook is a list of prompts; where the prompts came from is
  provenance, not structure.
- **Rewriting a step's prompt.** The fenced prompt block is written once, by the
  author. New facts are appended to `Context:`; the prompt itself is immutable.
  So a step whose prompt turns out to be wrong is never edited: it is struck,
  and a corrected step is inserted after it (`references/step-amend.md`).
- **Deletion on completion.** Finishing a runbook flips a status and nothing
  else, and finishing a *step* removes nothing at all. Every removal is an
  explicit, confirmed act of its own command: `/runbook-clean` for a whole
  `[DONE]` runbook, `/runbook-prune` for the `[x]` steps of one that is still
  live. The second of those is a **mid-life** event, which nothing else in this
  document anticipated: a runbook is not only authored and then finished, it is
  also trimmed while it runs, which is why a removed step's id survives on
  `Archive:` rather than vanishing with the step.
- **Nested runbooks.** A step whose prompt runs `/runbook-run` is forbidden —
  see the decision under the orchestrator.
- **Being a session-handoff mechanism.** That is
  [session-continuity](./session-continuity.md), a different store with a
  different shape. A runbook is a plan for work not yet done; a session file is
  a snapshot of work in flight.
- **State the CLI reads.** No `chosko-llm` subcommand walks `.claude/runbooks/`.
  Runbooks are input to agents, never to tooling; the rule that the filesystem
  plus frontmatter is the CLI's only state is unchanged.
- **Reviewing a step's work.** The orchestrator reads `QUESTIONS FOR USER` and
  `DONE`; it does not review, re-test, or second-guess a subagent's commit.
  Review is [task-peer-review](./task-peer-review.md)'s job and is invoked, when
  wanted, from inside a step's prompt.

## Architecture

Built on the repo's existing shape per [product-design.md](../product-design.md):
shipped commands and skill folders under `commands/` and `skills/`, installed by
copy into `$CLAUDE_HOME`.

### The seven shipped artifacts

| Artifact | Kind | Job |
|---|---|---|
| `skills/runbook-run/` | skill | the orchestrator, plus the shared reference files |
| `commands/runbook-create.md` | command | authors a runbook, or appends steps to one |
| `commands/runbook-list.md` | command | read-only listing with status and progress |
| `commands/runbook-describe.md` | command | read-only compact summary of **one** runbook, lines extracted from its body |
| `commands/runbook-prune.md` | command | plan-and-confirm removal of the `[x]` **steps** of one runbook |
| `commands/runbook-clean.md` | command | plan-and-confirm removal of `[DONE]` runbooks |
| `skills/runbook-suggest/` | skill | auto-triggering one-line suggestion, asks nothing |

Seven separate features in the shipped catalogue, each with its own frontmatter
and `version:`, exactly like every other feature in this repo — not one skill
with verbs. They are one *production* feature because they share an artifact and
are useless apart; `/task-add` splits them into at least one task per artifact
plus documentation.

**Ship order: `runbook-run` first**, then `runbook-create`, then `runbook-list`,
`runbook-describe`, `runbook-clean` and `runbook-prune` in any order, then
`runbook-suggest` last. The order is forced by the dependency graph below: five
artifacts cite files that live inside the runbook-run skill folder, and
`runbook-suggest` proposes a command that must exist.

### Why the shared files live in a skill

`cmd-add` installs a skill with `cp -R` of the whole folder, so any file beside
`SKILL.md` ships with it; a command is a single `.md` file and can carry nothing
(see [shared-phase-engine](./shared-phase-engine.md)). The schema and the
subagent contract are needed by more than one artifact, so they must live in a
skill folder, and runbook-run is the natural host:

```
skills/runbook-run/
  SKILL.md                        the orchestration protocol
  references/
    runbook-schema.md             the artifact: store, body, index, statuses
    subagent-contract.md          the preamble, OPERATING RULES, RELAY CHILD RULES
    step-amend.md                 amending one step: strike, insert, Context: facts
    inline-contract.md            the INLINE RULES a session follows under --inline
    body-migration.md             renaming a legacy body to <id>-<name>.md
    parking.md                    parking a step under the unattended policy
```

Consumers cite them by a path relative to the citing body, never by an absolute
install home — that is the only form correct under both a global and a
`--local` install:

```
./references/runbook-schema.md              from skills/runbook-run/SKILL.md
../runbook-run/references/runbook-schema.md from another skill's SKILL.md
../skills/runbook-run/references/…          from a command
```

This is the pattern the vendored `claude-council` skill already uses for its own
files, and the one `shared-phase-engine` generalizes.

The prompt-quality rules stay in `runbook-create`'s body: they have exactly
one consumer, and a shared file with one consumer is indirection without
benefit. Each file in the folder is there for one of two reasons — more than
one feature reads it by path, or `/runbook-run` loads it only on a branch a
default run never takes — and each has one owning feature:

- `runbook-schema.md` and `subagent-contract.md` — this feature; read by every
  run and by the rest of the suite.
- `step-amend.md` — [owner-amend-arms](./owner-amend-arms.md); read by path by
  the features that amend a step, never by `/runbook-run`'s own body.
- `inline-contract.md` — [runbook-inline](./runbook-inline.md); read once per
  run, only under `--inline`.
- `body-migration.md` — [runbook-id-filenames](./runbook-id-filenames.md);
  read only when a block's `File:` is not yet `<id>`-prefixed.
- `parking.md` — [unattended-parking](./unattended-parking.md); read only when
  the policy resolves to `unattended`, or when a `[P]` step is selected or
  blocks selection.

### The store

One file per runbook, uniquely named, many coexisting, all committed:

```
.claude/runbooks/<id>-<name>.md     the runbook
.claude/RUNBOOKS.md                 the index, mirroring TASKS.md's shape
```

`<name>` is kebab-case and is the identifier. Runbooks are committed — the
deliberate opposite of the open question hanging over `.claude/sessions/` —
because the work is executed across machines and cloud sessions and the `Done:`
lines are the record of what happened.

The index block's `File:` line is the authority for a body's path. Every
command opens a body at the path `File:` holds and never builds it from the
name. That is what lets a body written before ids reached file names keep its
`<name>.md` path until it is renamed; see
[runbook-id-filenames](./runbook-id-filenames.md).

Beside the name, each runbook carries a numeric **id**, and the index carries a
`Last runbook number:` counter to assign them from. This reverses the original
decision recorded here — that names were the only identifiers, exactly as in
`FEATURES.md` — and the reversal is narrow: the id is a **command-line alias**,
not the identity. The id appears in the body's file name, but messages still
name the runbook, the body carries no id of its own, and the index stays the
id's authority. What it buys is that a runbook can be referred to by a number
rather than a kebab-case string, the way a task already can. Every command
taking a runbook accepts it as `<id>`, `<name>` or `<id>-<name>`, and resolves
it to exactly one runbook. **All digits is an id. An exact name is that name.
`<id>-<name>` is that runbook only when both halves agree**; when they don't,
it is an error naming the runbook the id belongs to, never a fallback to
either half. A kebab-case name can never be all digits, so an id and a name
never collide.

Making the id *primary* was considered and rejected: it would break every
existing invocation form, the `--append <name>` resolution and the
name-collision rule, and buy nothing the alias does not.

The name-collision rule carries one restriction: a new name whose first kebab
segment is all digits (`2026-migration`) is refused with a suggested
alternative, the same way a taken name is. That keeps a name from ever
reading as `<id>-<name>`.

### The body schema

````markdown
# Runbook: <name>

Created: 2026-08-24 · Source: /architect run · Model: opus
Last step number: 7
Sequencing: 1–4 ordered (all three edit skills/task-implement/SKILL.md); 5–7 independent.
Companion: .claude/sessions/2026-08-24-1430-ecc-import-architecture.md
Archive: 1, 2

## [ ] 1. <title>

Depends on: none

Needs: agent

Context: none

```prompt
<self-contained prompt: names the document to read first, carries every
decision that exists nowhere on disk, may open with a slash command>
```

## [ ] 2. <title>

Depends on: 1

...

## Do not re-propose

- <option already assessed and rejected, with its reason>
````

Header fields: `Created:` and `Source:` are provenance; `Model:` is the model
every step is spawned with; `Sequencing:` is optional and one line when present,
carrying only *why* this is the order where list position and `Depends on:`
cannot show it ("1–4 all edit the same file") — never changed after authoring,
so it cannot grow. `Companion:` is optional — a background
document offered to every step, which in the reference file was pasted into all
seven prompts by hand. `Execution policy: attended|unattended` is optional
too — absent means `attended` — and says what a run does with a question
nobody present can answer; `/runbook-create` writes it only when asked, and
`/runbook-run --attended` / `--unattended` overrides it for one run
([unattended-parking](./unattended-parking.md)).

Two further header fields are optional and came later, both of them the index's
own arrangement repeated one level down:

- **`Last step number:`** — the highest step id **ever assigned** in this
  runbook, not the highest currently present. It only ever increases, the next
  unused step id is this value plus one, and it is **never derived with
  `max()`** over the headings. This is `Last runbook number:`'s rule and
  `TASKS.md`'s, for their reason: once a step can be removed, a derived counter
  drops and hands a removed step's id to the next step written, repointing every
  reference recorded before the removal — a `Depends on:` line, a `Failed at:
  step <n>`, a `Context:` bullet, a commit message — at the wrong step.
- **`Archive:`** — optional, last in the header, after `Companion:`. The
  ascending comma-separated list of step ids `/runbook-prune` has removed from
  this body, and **an id on it counts as `[x]` everywhere a marker is read**.
  That one rule is what keeps a surviving `Depends on:` naming a pruned step
  resolvable and the `Steps:` count honest once the steps it counted are gone.
  It is a bare id list: no titles, no `Done:` lines, no shas — the record of
  what those steps did is in the commits they made. A runbook never pruned
  carries no such line, and one is never written empty.

A body with **no `Last step number:` line** is legal — every body written before
the field existed has none — and is backfilled in place, to the highest id
present, by the first of `/runbook-create --append` and `/runbook-prune` to
write it. The prune's backfill runs *before* any step is removed and counts the
steps about to go, so a prune can never lower the next append's id. There is no
bulk migration, the same way there is none for `File:` paths.

`## Do not re-propose` is optional, global to the runbook, and appended to every
spawned prompt. The reference file carried exactly such a section and it was
load-bearing: without it a fresh agent re-proposes what a council already
rejected.

Step markers, in the `##` heading:

| Marker | Meaning |
|---|---|
| `[ ]` | pending |
| `[~]` | in progress |
| `[x]` | done — a `Done:` line follows |
| `[!]` | failed — a `Done:` line follows, opening with the reason |
| `[P]` | parked — a `Context:` bullet carries the question; [unattended-parking](./unattended-parking.md) |

The `Done:` line does not exist until a run writes it. By default it is one
terse line — `Done: <YYYY-MM-DD>, commit `<sha>` (<N> files, +<X>/-<Y>).` —
with the sha and diffstat taken from the agent's report. The decisions taken
while executing and any premise in the step that turned out to be wrong are
added only when a later reader of the runbook would be misled without them.
The hand-run version recorded all three every time, but mandating them in a run
turned the line into a place to narrate process — per-round review tallies,
touched files, restated prompts, resumption narrative — until runbook bodies
grew unreadable; those never belong on it.

A pending step can also be **struck** after authoring, per
`references/step-amend.md`. It is written `[x]` with a `Done:` line opening
`struck — <reason>` and no commit sha, since there was no commit. It is never
deleted or renumbered, because another step's `Depends on:` may name it. No new
marker is needed: `[x]` is what a dependency waits for and what `Steps:` counts,
so a struck step releases its dependents and still lets the runbook reach
`[DONE]`. A struck step's `Done:` line is the one `Done:` line not written by a
run.

A step carries an optional **`Needs:`** field — `agent` (the default, and
absent in the common case), `agent+human`, or `human` — saying whether
executing it requires a person. The vocabulary is deliberately the task suite's
`Target:`, so the two stores read alike. It is authored by `/runbook-create`,
at the moment the author still knows, and it is descriptive rather than
enforcing: nothing gates on it and no run refuses a step because of it. Its job
is to let a reader see, before starting, which steps mean the run cannot be
left unattended — the one thing a `Depends on:` graph cannot tell them, and the
reason `/runbook-create`'s confirmation gate calls those steps out.

A step carries no `Produces:` field declaring whether it ends in a commit or a
report. It was considered, for classifying an ambiguous result more
confidently; it is not adopted, because the classification rule below is
already unambiguous without it and a field the author must predict correctly is
a field that will be wrong.

### Status vocabulary

Four statuses, in `.claude/RUNBOOKS.md`, deliberately distinct from both
`TASKS.md`'s and `FEATURES.md`'s vocabularies so a grep never confuses them:

| Status | Meaning | Written by |
|---|---|---|
| `[PENDING]` | authored, not started, or started and interrupted — or waiting on a `[P]` step, which the index's `Parked:` line says | `/runbook-create`, `/runbook-run` |
| `[RUNNING]` | a step is executing now | `/runbook-run` |
| `[FAILED]` | a step reported failure or an unreadable result; the run halted | `/runbook-run` |
| `[DONE]` | every step is `[x]` | `/runbook-run` |

There is no `[SKIP]`: a runbook is authored complete, and a step nobody wants is
struck rather than carried as a tombstone with a status of its own. "Authored
complete" is about how a runbook *starts*, not a promise that its body never
changes afterwards: `/runbook-create --append` adds steps to a live runbook and
`/runbook-prune` removes finished ones from it, and neither needs a fifth
status — an appended step is `[ ]` like any other, and a pruned step's id is
`[x]` from `Archive:`.

### The index block

`.claude/RUNBOOKS.md` mirrors `.claude/TASKS.md`'s block shape **and its
counter**:

```
# Runbooks

Last runbook number: 7

---

## 3. <name> — <one-line title>

Status: [PENDING]
File: .claude/runbooks/<id>-<name>.md
Created: 2026-08-24
Source: /architect run
Steps: 0/7

---
```

`Steps:` is `<done>/<total>`, where done counts `[x]` only — and **every id on
the body's `Archive:` line counts toward both halves**, since it is `[x]` and it
was a step. Total is the steps present plus the archived ids; done is the
present `[x]` steps plus the same archived ids. A prune therefore changes
neither number: a runbook pruned to nothing still reads `7/7`, not `0/0`, which
is what keeps the count derivable from the body alone — from its steps and its
header together. A line
`Failed at: step <n> — <reason>` is present only while the status is
`[FAILED]`, and is removed when a re-run clears it; a line
`Parked: steps <ids>` is present only while at least one step is `[P]`, the
same rule applied again ([unattended-parking](./unattended-parking.md)).

`Last runbook number:` tracks the highest id ever assigned, only ever
increases, and is stored rather than derived with `max()` — `TASKS.md`'s rule,
for `TASKS.md`'s reason: a derived counter hands a pruned runbook's id to the
next one, and every reference written down before the prune then points at the
wrong runbook. Survivors of a prune are never renumbered. `/runbook-create` is
the only assigner and the only thing that advances the counter; an append
assigns nothing.

The index is a summary: with one exception it holds nothing that is not
derivable from the body, so a hand-edited body is reconciled by re-reading it,
and `/runbook-list` never has to open a body. The exception is the id and its
counter, which are assigned rather than derived and therefore live only there.

An index written before ids — no counter line, no ids in the headings — is
backfilled in place by the first command that **writes** it: `/runbook-create`,
`/runbook-clean` or `/runbook-run`. A read-only command never does;
`/runbook-list` renders an id-less block with `-` and leaves it, which is the
same rule that stops it correcting a `Steps:` count it thinks is wrong.

---

### `/runbook-run` — the orchestrator

**The execution loop.** Steps 5 and 6 below, and the orchestrator's contracts
that follow — it reads only `CLAUDE.md`, the runbook and the index (plus, at
run end only, the step reports it already holds, for the closing report's
*Follow-ups* group), writes only the runbook and the index, and never does a
step's work — are **default-mode contracts**. Under `--inline` they apply as
[runbook-inline](./runbook-inline.md)'s contract table scopes them.

1. **Resolve.** Read the index block and the body. An unknown name reports the
   available ones. A `[DONE]` runbook with no `--only`/`--from`/`--to` says so
   and stops rather than doing nothing quietly.
2. **Re-read the body.** At the start of *every* step, not once per run. This
   is deliberate and does two jobs: it reconciles a body edited by hand between
   steps, and it is what makes steps appended mid-run by `/runbook-create
   --append` picked up by the run already in progress. There is no separate
   reconciliation mechanism because this one is free.
3. **Select.** The first step whose marker is `[ ]`, `[~]` or `[!]`, whose
   every `Depends on:` step is `[x]`, and which lies within the run's selection
   bounds — `--from N` skips steps below N, `--to N` skips steps above N, and
   the bounds are re-applied against the body just re-read rather than resolved
   once into a fixed list, so a step appended mid-run inside the range is run.
   A `[~]` step is one a previous run was interrupted in; it is reported as
   such and re-run. A `[!]` step is re-run with its failure already recorded in
   `Context:` by the run that failed. If
   steps remain but none are selectable, that is a dependency deadlock: report
   the blocked steps and their unmet dependencies, and stop — unless one of
   them is `[P]`, which is the end branch of
   [unattended-parking](./unattended-parking.md): the run is waiting on an
   answer, and ends `[PENDING]` rather than failing.
4. **Mark.** Set the step to `[~]` and the index status to `[RUNNING]`.
5. **Spawn** one subagent, fresh context, with the assembled prompt below and
   the model from the header (`--model` overrides for the whole run).
6. **Wait.** A spawn returns asynchronously — the call yields an id and the
   result arrives later as a separate notification. Nothing else happens until
   it does. This is the single most dangerous point in the whole feature: a body
   that treats the spawn's return value as the result will tick a step that
   never ran and commit the lie.
7. **Handle the result** — the four cases under Interfaces and contracts,
   plus the fifth row `unattended` adds.
8. **Commit** the runbook and the index, then loop to 2. When no `[ ]` steps
   remain, set the index to `[DONE]`, commit, and give the closing report —
   the run's last act, after the final commit. It is given at every point a
   run stops, not only here: at a `--to` / `--only` / `--steps` bound, at
   the parked end branch, at a user-requested stop after a step (even with no
   bound to that step) and at a failure halt, always once per run and never
   per step. Its *Follow-ups* group is where `/follow-ups`' rules are
   applied, the command's body read and never invoked
   ([unattended-parking](./unattended-parking.md) § The closing report). The
   report adds no commit and flips no status, so it never dirties the tree
   the run just cleaned; with `/follow-ups` not installed the group holds
   the run's own items only, silently.

**The chat contract.** Between steps the run says two lines per step: a
progress line when the step starts — `Step <n> running. Current run progress
(<k>/<m>). Total runbook progress (<x>/<y>).`, where `k` counts the steps
this run has finished plus the one now starting, `m` the steps this run will
touch — every selectable `[ ]`, `[~]` or `[!]` step in range, capped by
`--steps N`, counted once at launch after any pre-ask is answered, a step
being selectable there when every `Depends on:` is `[x]` or is itself a
counted step; a step that joins the run later — appended inside the range, or
unparked by a reply in chat — runs without raising `m`, and `k` holds at `m`
on it, so `k` never exceeds `m` — and `x/y` is the index's `Steps:` counter as it
stood at launch, `x` raised by each step this run finishes plus the one now
starting; a step that parks or fails adds to neither `k` nor `x` — and one
line at its end —
`Step 4 done (abc1234). Starting step 5.`, or the failure line — and narrates
nothing else: not the spawn, the wait, the classification, the `Done:` write
or the commit. On a forced mid-step turn the progress line is the only status
line besides the spawn relay's own. Three things are never suppressed:
relayed `QUESTIONS FOR USER` blocks and the spawn relay's lines, because a
run that needs an answer has to ask for it at once, and the one line that
prints a follow-up when it arises mid-run, because the list itself is printed
only on demand (`follow-ups-resolve` § DURING A RUNBOOK RUN); quiet applies
to narration only. The **closing report is
the record of the run** instead, in the same two groups `/task-implement` and
`/task-review` close in, and it reads the same way at completion, at a
bound, at the parked end branch and at a failure halt. *For the record*
comes first: one line per step the run executed, in list order, `<step n> —
<outcome, commit sha and diffstat> — <what changed in one line; decision or
wrong premise flagged; questions relayed and their answers>`, then any
run-level deviation on one line. *Follow-ups* follows, one numbered list at
whatever length each item needs: the **feature completion candidates** the
step reports named with one question, flip them to `[DONE]` in
`FEATURES.md`?; a failed step with its reason and what the agent said; a step
left `[~]` to resume; every step left `[P]` with its question verbatim and the
steps waiting on it; the steps left outside the range, outside the `--steps`
count or never started; and what `/follow-ups`' rules yield applied to the
run's reading, two items naming the same action merged — the one list
[unattended-parking](./unattended-parking.md) § The closing report
specifies. An empty group prints its heading and `none`.

Keeping the per-step entries and grouping them under *For the record* is what
makes the report exhaustive and scannable at once: the record of what
happened is read first, and whoever has to act reads a short numbered list
nearest the prompt. The numbering is the reply handle, exactly as it is in
`/follow-ups`' list — it starts at 1 in every report and means nothing else, so
a user answers "2 and 4" instead of quoting a slug back, and a number naming
a parked step's question is that step's answer. It costs no extra
reading: the `Done:` lines and the step reports are already in hand, so the
read scope is untouched. There is no opt-out flag, and `--inline` changes none
of it: a user who wants live detail has the per-step commits. The flip question
is asked once, in that group, and no
candidate line is printed when there are none. A step's own agent is barred
from asking it, since a relayed approval gate would halt the runbook mid-run.
The orchestrator proposes and never writes `FEATURES.md`: acting on the answer
is conversation after the run, and the write set stays the runbook and the
index.

**The spawned prompt**, assembled in this order so the operating rules are the
last thing the agent reads. Parts 1–4 are the only text the orchestrator
writes, and they are bound by a brevity rule: they never restate anything the
step's own prompt will cause the agent to read — task bodies, feature
documents, context files, the backlog. The orchestrator never opens a step's
task body, or any document the step names, to compose them; its read scope
bounds prompt authoring as it bounds the step's work. Parts 5 and 6 are outside
the rule.

1. **Preamble** — orient in a fresh session: read the project's `CLAUDE.md` and
   follow its navigation instructions as written — the index of each navigation
   layer, then only the files relevant to this step, never a whole layer. It
   also names the runbook and step this agent is executing, which is what lets a
   step's subagent use `/runbook-create --append` with no name. The
   orchestrator itself reads `CLAUDE.md`, the runbook and the index, and nothing
   else — it never opens a navigation layer, since it touches no source.
   The preamble carries exactly what the agent cannot derive — the navigation
   instruction, the runbook name and the step number (plus the one
   `--relay-spawns` sentence when that flag is passed, and the one sentence
   stating the run's policy under either value — *This run is attended* or
   *This run is unattended*, [unattended-parking](./unattended-parking.md))
   — and nothing more.
2. **Background** — the `Companion:` document, if the header names one.
3. **Do not re-propose** — the runbook's trailing section, if present.
4. **Context** — the step's `Context:` bullets, if any.
5. **The prompt** — the fenced block, verbatim. Never paraphrased, never
   trimmed, never merged with the surrounding material.
6. **OPERATING RULES** — verbatim from `references/subagent-contract.md`. A
   relay child's prompt carries a second verbatim block from that same file,
   **RELAY CHILD RULES**, pasted ahead of this one.

Both blocks are fixed text, which is why they live in a reference file rather
than in prose the orchestrator composes. `OPERATING RULES` tells the subagent
that it cannot talk to the user; that at any clarifying question or approval
gate it must stop and end its turn with `QUESTIONS FOR USER` followed by the
questions, the options, a recommendation for each, and — at an approval gate —
the full draft; that it must follow the default commit behaviour of whatever
skill it invokes and add no flag the user did not type; that it must never
edit the runbook or the index; which runbook and step it is executing; and that it must end with `DONE` and a
concise report naming the commit sha — omitted when the work made no commit —
the decisions taken, and any premise in the prompt that proved wrong, a
finished turn without the literal `DONE` being a hard failure. Three further
lines are
[unattended-parking](./unattended-parking.md)'s: the runbook-WIP dirty-tree
prompt answered `proceed` by the agent itself, and two rules conditional on
the preamble's unattended sentence.

**The question relay.** The orchestrator compresses, it does not answer. A
relayed question is rendered as one fixed block:

```
Step 3 of 7 — Peer review — the agent is asking (round 1):

  <the question in one or two lines>

  a) <option> — <what it costs>
  b) <option> — <what it costs>

Recommendation: (b), because <one line>.
```

At an approval gate the block carries the agent's plain summary of the draft,
per [interaction-policy](./interaction-policy.md); a `show` reply is relayed
to the agent like any answer, and its next turn carries the draft whole,
relayed unchanged. The user's answer is relayed to the **same** subagent, whose context is
intact, and the loop repeats for as many rounds as it takes. The orchestrator
may add facts it already holds — a `Done:` line from an earlier step that
answers the question — and must say that it is doing so. It may never invent a
decision on the user's behalf, and it never asks the user to re-state something
an earlier step already settled.

That relay is the `attended` policy's. Under `unattended` the same result
takes the fifth row instead — the step is parked, its question stored and
printed under a number handle, and the run goes on — per
[unattended-parking](./unattended-parking.md); the orchestrator still
compresses and never answers.

**The relay in the subagent position.** The depth budget below permits an
orchestrator that is itself a subagent — that is what allows a runbook to be
driven from a batch parent — and such an orchestrator cannot address the user
at all. It behaves identically: it emits the same fixed relay block as its own
final turn, under a `QUESTIONS FOR USER` heading, for its parent to carry, and
resumes when the answer comes back. Approval gates carry the plain summary
there too, with `show` fetching the draft for the parent's user, the one
approving it. In neither position does it answer on the user's behalf.

**Fact propagation.** When a step's report changes a fact a later step relies
on, the orchestrator appends a dated bullet to that step's `Context:` naming the
correction. This is the mechanism that made the hand-run version work: step 1
discovered that `parse_frontmatter` gates emission on a key allowlist,
contradicting a "verified fact" carried by step 4, and the correction was folded
in before step 4 ran. The prompt block itself is never edited — a reader must
always be able to see what was originally asked and what was learned since,
separately.

**One run per runbook.** Two concurrent runs of the same runbook are forbidden.
A `[RUNNING]` status in the index blocks a second `/runbook-run` of that name,
which reports the runbook as already running and stops. The single exception is
resuming in the same session and the same working tree, signalled by a `[~]`
marker present in the tree: `[~]` is deliberately never committed, so its
presence locally means this tree is the one that was interrupted. `[RUNNING]` in
the index plus `[~]` in the tree is the whole resume signal — there is no
staleness heuristic, no timestamp, and no lock file, which would be state this
repo does not keep.

**Nested runbooks are forbidden.** A step whose prompt invokes `/runbook-run` is
rejected by `/runbook-create` at authoring time and refused by `/runbook-run` at
spawn time, so a hand-written runbook cannot smuggle one in either. The reason
is the depth budget: the orchestrator occupies one level and the step's agent a
second, and a nested orchestrator would leave nothing for the work.

**Depth budget, and the spawn relay that mostly retires it.** With the
orchestrator at one level and the step's agent at a second, whether anything
that agent spawns has a level to occupy depends on the environment: nesting to
depth 3 was verified locally on 2026-08-24, a cloud subagent cannot spawn at
all, and depth 4 has never been probed anywhere. That limit is what breaks a
step whose prompt itself wants a subagent — `/task-implement --review --rounds
2`, which wants an implementor and then a reviewer.

The **spawn relay** answers it without needing another level. Where a step's
agent finds it cannot spawn, it writes the child's prompt to a file under
`$TMPDIR` and ends its turn with the literal `SPAWN REQUEST`, naming a prompt
path, a result path and a model. The orchestrator spawns that child **at its own
nesting level** — sideways, not down, which is the whole mechanism — waits for
it, and replies to the suspended caller that the result file is ready. It
**opens neither file**: it forwards paths, which is what keeps the child's
output out of its context, and is the same discipline as the question relay's
*compresses, does not answer*. The child is bound by its own verbatim block,
`RELAY CHILD RULES`, pasted ahead of the operating rules, rather than by prose
the orchestrator composes per spawn, and that block overrides any output
destination a skill the child invokes sets for itself: the result file is the
child's return channel, whatever the skill says about replying in the turn or
writing nothing to disk. The one stated exception to *forwards, does not read*
is an existence check on the result path before the caller is told the file is
ready. A missing or empty file, or a child turn that carries no marker and is
not a report of failure, buys the same child one re-prompt, and a second miss
fails the step; a child that reports failure fails it at once.

Four decisions inside it are worth naming:

- **Detection belongs to the subagent, not the orchestrator.** Only the agent
  that needs the tool can observe whether it has it; an orchestrator-side probe
  measures the orchestrator's environment and costs a spawn per run to do it.
  `--relay-spawns` forces the mode where the environment is already known flat,
  but it enables nothing — without it the subagent's own detection is the
  trigger, and a run where nesting works behaves exactly as before.
- **Relay files live under `$TMPDIR`, never in the repository**, so no scratch
  file can reach a commit and no `.gitignore` entry is needed. They are
  transient message-passing, not state, which is what keeps the repo's
  no-state-files rule intact.
- **A child's own `SPAWN REQUEST` is served identically**, so a logical call
  chain of any depth stays flat. A cap of eight relay rounds per step turns a
  loop into a `[!]` failure rather than an unbounded run nobody is watching.
- **A failed relay is a step failure, never a silent degrade.** An agent that
  quietly does the reviewer's work in the implementer's context destroys the
  fresh context that was the reviewer's entire point and produces a `Done:`
  line that lies — the one outcome this suite is built to prevent.

Authoring has a cheaper answer where it applies, and `/runbook-create`
prefers it: a step that would need a nested spawn is usually better written as
two steps, each spawned by the orchestrator directly. That is a preference
rather than rule 9's rejection, because a skill that spawns internally cannot be
split by an author who does not know it will — which is exactly the case the
relay covers at run time. A reviewed task is the step it deliberately does not
split: `/task-implement --review` lands the task and the review's fixes as one
commit, which an implement step followed by a review step would make two, so
the review stays inside the task's step and the relay serves its reviewer.

The relay does not lift the ban on nested runbooks: that one is refused for the
orchestration it duplicates, not for the depth it costs.

---

### `/runbook-create` — authoring and appending

Two orthogonal axes: **where the steps go** (a new runbook, or appended to an
existing one) and **where the material comes from** (the current conversation,
or a from-scratch description).

**Target: new or append.**

- `/runbook-create <name>` — a new runbook under that name. A single kebab-case
  token is read as a name; anything longer is read as a description.
- `/runbook-create --append <name>` — appends steps after the last existing step
  of that runbook.
- `/runbook-create --append` with no name targets the **current** runbook when
  the session is running one. The orchestrator session knows which that is; a
  step's subagent knows because the spawned prompt names its runbook. With no
  current runbook it is an error naming `--append <name>`.
- `/runbook-create` with no arguments asks which: a new runbook (name given
  free-form) or an append to an existing one, listed from `.claude/RUNBOOKS.md`
  with non-`[DONE]` runbooks first and the currently running one first of all.

Appending is a flag rather than a separate `/runbook-append` command because the
interview, the prompt-quality rules and the confirmation gate are identical in
both directions; only the write target differs. A second command would duplicate
the entire authoring apparatus to change one path.

**Append rules.**

- Numbering continues from the header's `Last step number:` counter: the new
  steps take the next unused ids, counter + 1 onward, and the counter is
  advanced to match. It is never derived with `max()` over the existing
  headings — that is what keeps an id unique after `/runbook-prune` has removed
  the step that held the highest one. A body with no counter line is backfilled
  to the highest id present before any id is assigned.
  The id continues; the position need not — under
  `--before <step>` / `--after <step>` the new steps are written at that
  step's place in the list, so the step at the foot need not be the
  highest-numbered one.
- `Depends on:` may reference existing steps, including completed ones.
- The `Sequencing:` header line is never touched — not extended, not
  replaced, not added to a runbook that has none. It is fixed at authoring
  time; a dated fact an appended step needs goes in its prompt, and a fact
  learned later goes in its `Context:`.
- Existing steps are never edited. Ownership stays by line; an append adds
  new steps — at the foot, or between two existing ones — and changes no line
  of any step already there, nor moves or renumbers one.
- Appending to a `[DONE]` runbook flips it back to `[PENDING]`: there is
  unfinished work again, and the status has to say so.
- Appending to a `[FAILED]` runbook leaves it `[FAILED]`. The halt still needs a
  decision and adding steps does not resolve it.
- Appending to a `[RUNNING]` runbook is allowed **only from the running session
  itself** — one session, one tree, no race. The run picks the new steps up at
  its next step re-read.
- The index `Steps: <done>/<total>` is updated.

**Source: conversation or from scratch.**

*Conversation mode* is the default when no description is given, and the mode
the feature exists for: the decisions, the rejected options and the verified
probes are all still in context, and every one of them is a candidate for a
prompt body. The source is the **most recent** enumerated follow-up list in the
conversation. Earlier lists are superseded and ignored, except for items still
outstanding, which are carried forward. The confirmation gate shows the
resulting list so the user can strike or add, which is what makes a wrong pick
cheap.

*From-scratch mode* takes a free-form description. Nothing is in context, so the
material is gathered by a short interview, asked as one batch with a recommended
answer for each so it can be settled in a sentence:

1. **What must be true when this runbook is finished?** The end state, which is
   what makes the last step recognizable as the last step.
2. **What are the steps, in order?** Titles are enough at this stage.
3. **Which steps must precede which, and why?** The reason, where list position
   and `Depends on:` cannot show it, is the part that goes on the optional
   one-line `Sequencing:` — "1–4 all edit the same file" is worth more to a
   future reader than a dependency graph. No such reason, no `Sequencing:` line.
4. **For each step, which document should the agent read first?** A step with no
   such document needs its evidence inline instead, which is worth knowing now
   rather than at write time.
5. **What has already been decided, tried, or rejected?** This becomes the
   material for the prompts and for the optional `## Do not re-propose` section.
   It is the question from-scratch mode exists to ask, because unlike
   conversation mode there is nothing else to harvest it from.

A sixth question — the model — is asked only when the default (`opus`) is not
wanted.

**The prompt-quality rules**, enforced against every step before the file is
written and stated in the command body so the authoring agent applies them
rather than approximating them:

1. **Self-contained.** An agent with no history of this conversation can execute
   it. This is the rule the other nine serve. Self-contained means *complete
   given what the invoked command reads*, not exhaustive: a prompt that invokes
   a skill which reads its own inputs from disk is complete as the bare
   invocation.
2. **Names the document to read first.** Or, where there is none, carries the
   evidence inline — the reference file's step 1 opened with "This has no
   feature document. All its evidence is here" and then supplied it. When the
   invoked command names that document itself (`/task-implement 134` reads
   `.claude/tasks/134.md`), the prompt does not repeat it.
3. **Carries every decision that exists nowhere on disk — and nothing that
   already does.** Anything settled in conversation and not yet written to a
   file is invisible to a fresh agent and will be re-litigated, usually
   differently. The converse is equally binding: restating what a task body, a
   feature document or `CLAUDE.md` already says duplicates it, and the duplicate
   drifts. The correct prompt for an authored task is one line —
   `/task-implement 134 --review`, its review flags the default below — because
   the body carries its decisions, its pre-authorisations and its verification,
   and `/task-implement` checks its preconditions. One-line prompts are the
   expected case, not a shortcut.
4. **States its sequencing and why.** Not "do this third" but "this goes last of
   the four that touch `skills/task-implement/SKILL.md`".
5. **States what must not be re-proposed.** Options already assessed and
   rejected, and recommendations already overruled. Step-specific ones go in the
   prompt; runbook-wide ones go in `## Do not re-propose`.
6. **Uses an existing slash command where one fits**, in its real argument form
   — `/task-add feature=<slug>`, not a paraphrase of what it does.
7. **References no path that will not exist at run time.** In particular nothing
   under `docs/`, which is authoring-time-only and never installed.
8. **Produces one deliverable.** A step that lands two unrelated artifacts is
   two steps, because half of it succeeding has no honest marker.
9. **Never invokes `/runbook-run`.** Nested runbooks are forbidden; a step
   proposing one is rejected here rather than at spawn time.
10. **Prefers two steps to a step that needs a nested spawn — except a
    reviewed task.** A `/task-implement --review [--rounds N]` step stays one
    step, so the reviewed task lands as one commit; the spawn relay covers its
    reviewer.

**Review flags on `/task-implement` steps.** Every `/task-implement <n>` step
the command writes — new runbook or append, either mode, and the steps
`/pipeline-revise` asks it to insert — takes its review flags from a shipped
default, so no project has to state the rule in its own `CLAUDE.md`: a
documentation-only task — every path on its `Files:` line is project
documentation, the boundary `CLAUDE.md`'s versioning rule draws, a shipped
feature body never one — gets none, every other task `--review`, and a task
the author judges complex or error-prone `--review --rounds 2`. The flags are
never asked and never shown at the gate, whose table stays the shape. A flag
the user or the source follow-up list names for a step wins for that step.
The project turns the default off with the opt-in `CLAUDE.md` line
`Runbook review policy: auto | off` — absent meaning `auto`, `off` writing no
review flag — which `/project-setup` offers. Without the `task-review` skill
no flag is written, rather than a step that fails at run time, and the
closing report says so.

A step failing a rule is fixed before the file is written, and the fix is named
in the confirmation report rather than applied silently — the user is the only
one who knows whether a missing decision was an omission or a deliberate
delegation.

**Where authoring-time facts go.** `Context:` is written as `none` at authoring
time in the common case. The decisions a prompt needs belong **inside** the
prompt, which keeps the fenced block pasteable into a fresh session on its own —
the property the reference file had, and the reason a runbook remains executable
by hand if `/runbook-run` is unavailable or the user simply prefers to drive it.
`Context:` is the run's field: corrections, failure notes, and facts learned by
earlier steps.

**First use and naming.** `.claude/runbooks/` and `.claude/RUNBOOKS.md` are
created on first use, the index with its title line and `Last runbook number:
0` and nothing else. Creation is silent and idempotent; a project
needs no setup step and `/task-setup` and `/project-setup` are untouched. A name
already present is refused with a suggested alternative rather than
disambiguated automatically, since a runbook is referred to by name for the
length of its execution and two similar names are a real hazard. Names of
removed runbooks are not reserved: nothing holds a persistent pointer to a
runbook the way `Preconditions:` lines point at task IDs.

**The confirmation gate.** Before writing, the command reports the proposed
shape — target runbook, step titles, sequencing line, dependencies, and any
rule-8 splits it made — and stops for approval. Only the shape: showing every
full prompt back is a wall of text that gets skimmed, and the prompts are in the
committed file a moment later, still editable before the first step runs. The gate exists to catch a
wrong order or a missing step, both expensive after the first step has run and
cheap now.

It commits and pushes the runbook it wrote by default; `--no-commit` leaves it
uncommitted, `--no-push` commits without pushing, and `--commit` is accepted
and changes nothing. A runbook is read by the next session, often on another
machine, and its review already happens at the gate above, where the prompts
are cheapest to fix before the first step runs.

---

### `/runbook-list` — the read side

One pass: read `.claude/RUNBOOKS.md`, parse each block's heading and its
fields, apply an optional status filter, print. It never opens a body file —
everything printed comes from the index, which is why the index carries
`Steps:` at all. This is
`/task-list`'s discipline of never opening a file under `.claude/tasks/`, and it
keeps the cost flat in the number of runbooks rather than in their size.

A missing or empty index is not an error: one line saying no runbooks exist and
naming `/runbook-create`.

```
  1. [DONE]     ecc-import-landing      7/7   2026-08-24  /architect run       Land the ECC import architecture
  2. [FAILED]   cli-dependency-field    2/5   2026-08-25  manual               Add a requires: field to the CLI
     ↳ failed at step 3 — the managed clone was on the wrong channel
  5. [PENDING]  context-layer-refresh   0/3   2026-08-26  /product-design run  Rebuild the context layer

  3 runbooks: 1 done, 1 failed, 1 pending.
```

The **id** leads the line so it can be typed at any other runbook command, and
the **one-line title** closes it — the field that makes a listing answerable
without opening anything, since a name is an identifier and not a description.
A block written before ids prints `-` in that column and is left alone; the
backfill belongs to a command that writes the index, and this one does not.

The `Failed at:` continuation is printed only for `[FAILED]` runbooks and is why
the field is carried in the index: the one thing a reader of a halted runbook
needs is why it halted, and making them open the file for a single sentence is
the friction that stops the listing being used. A block's `Parked:` line
prints as the same kind of continuation, `↳ parked: steps <ids>`, for the same
reason ([unattended-parking](./unattended-parking.md)).

The optional status argument is matched without brackets and
case-insensitively — `/task-list`'s existing convention. An unknown status names
the four valid ones rather than printing nothing, since a silent empty result is
indistinguishable from having no matching runbooks.

The listing writes nothing, runs no shell, and corrects no status however wrong
it looks. Reconciliation belongs to the command that already has the body open.

---

### `/runbook-describe` — the compact summary of one runbook

`/runbook-list` answers *which runbooks exist and how far did they get* for all
of them at index cost. `/runbook-describe` answers *what are this one's steps,
and how did the finished ones go* for one of them — moderately more than the
listing's one line, never a dump of the body. The two are a deliberate pair: a
`--verbose` flag on the listing would have destroyed the never-open-a-body
property the listing is built around, which is the whole reason this is a
separate command rather than a flag.

It takes one runbook by id, name or `<id>-<name>` and renders exactly this shape:

```
3. implement-ecc-import   [RUNNING]   4/7   —   Land the ECC import architecture
   Created: 2026-09-01   Source: /architect ecc-import   Model: sonnet

   [x] 1. Add the requires: field to the frontmatter contract
          done: a1b2c3d — added the field and its cmd-add resolution (+1 wrong premise)
   [!] 2. Wire cmd-rm's dependents guard            deps: 1
          done: FAILED — <first clause of the reason>
   [ ] 3. Update the authoring guide                 deps: 1, 2   needs: agent+human

   7 steps: 4 done, 1 failed, 2 pending.
   Step 3 needs a person present.
```

A **pruned** runbook — one whose body carries an `Archive:` line — renders one
further line, directly under the header line and printed **only** in that case:

```
3. implement-ecc-import   [PENDING]   3/5   —   Land the ECC import architecture
   Created: 2026-09-01   Source: /architect ecc-import   Model: sonnet
   Archived: 1, 2, 3   (pruned; counted as done)

   [!] 4. Wire cmd-rm's dependents guard            deps: 1
          done: FAILED — <first clause of the reason>
   [ ] 6. Update the authoring guide                deps: 1, 2

   5 steps: 3 done, 1 failed, 1 pending.
```

The ids go in the header region rather than beside the closing count because a
reader who meets them *after* the step list has already read a partial list as
complete — the exact failure the line exists to remove. They count as done and
as present in the closing count (§ *An archived id counts as `[x]`*), so
describe's total agrees with the progress figure in the heading line it printed
a moment earlier. A surviving `deps:` naming an archived id is printed verbatim
and never annotated; the two lines sitting in one render is the whole mechanism.
A runbook never pruned renders with no `Archived:` line and no changed count,
exactly as it did before — `Archive:` is absent on most runbooks and never
written empty — and a body pruned to nothing renders heading, header,
`Archived:` and count, which is a legal body and not an error.

The heading line is the index's (plus the `Failed at:` continuation for a
`[FAILED]` runbook), then one header line of `Created:`, `Source:` and `Model:`.
`Sequencing:`, `Companion:` and the `## Do not re-propose` count are not
printed. A step renders on one line as its marker — as the body carries it, so
the shape of the run reads down the left margin — its number and title, `deps:`
only when it has dependencies, and `needs:` only when an authored value is not
`agent`. A step with a `Done:` line gets at most one `done:` line, **summarised**:
the sha(s) and a short summary, wrong premises as a count only, and a `[!]`
step's line opening `FAILED —` with the first clause of its reason. No
`Context:` text is printed — a `[P]` step shows its marker and nothing of its
question, and a block carrying `Parked:` gets the continuation `/runbook-list`
prints ([unattended-parking](./unattended-parking.md)). A closing by-marker
count and the "need a person
present" line end it. There is no `--full` flag: a reader who needs the full
record opens the file.

The ```prompt``` blocks are **never** printed, in whole or in part, and never
read.

The read budget is **line extraction from exactly one body**: the command reads
`.claude/RUNBOOKS.md` and pulls only the lines it prints from the one runbook
asked about — the header fields `Created:`, `Source:`, `Model:` and `Archive:`,
step headings, `Depends on:`, `Needs:` and the
first line of each `Done:`, plus the prompt fence lines, read only to discard
matches that fall inside a prompt block — never a full read of the body, never a walk of
`.claude/runbooks/`. It never opens `.claude/tasks/` (archive included),
`.claude/domain/` or `.claude/context/`; a task id in a `Done:` line is printed
as written and never resolved. A malformed body is reported as found, not
compensated by reading more. Beyond that it behaves exactly like
`/runbook-list`: it writes nothing, runs no shell, and corrects no status, count
or marker however wrong the index looks against the lines it extracted.
Deriving its own closing count from the body's steps *and* its `Archive:` line
is derivation, not reconciliation — it is how that count is arrived at every
time — and it is what makes an index `Steps:` disagreement visible in the first
place. Reporting such an inconsistency in prose is fine; editing it is
`/runbook-run`'s, which re-reads the body every step.

---

### `/runbook-clean` — pruning

Removal is an explicit act because completion deletes nothing: the `Done:` lines
are the record of what was decided while the work was being done, and they are
re-read more often than anyone expects. But the store is committed and grows
without bound, and a directory holding a year of finished runbooks makes
`/runbook-list` useless for the one question it exists to answer.

It behaves exactly like `/task-clean`. Three stages:

1. **Resolve.** With no argument, every `[DONE]` runbook. With names, exactly
   those — and a named runbook that is not `[DONE]` is refused by name with its
   actual status rather than silently skipped, since the user asked for it
   explicitly and a silent skip reads as a successful removal.
2. **Plan and confirm.** Print each runbook to be deleted with its name, created
   date, and steps done/total, plus both paths — the body file and the index
   block — and ask. Nothing is written before an explicit answer. An empty plan
   says so and stops without asking anything.
3. **Remove and commit.** Delete each body file, remove each index block
   including its surrounding `---` rules, then stage exactly the deleted paths
   and `.claude/RUNBOOKS.md` and commit. Never a catch-all stage.

Only `[DONE]` is eligible. `[PENDING]` is unstarted work, `[RUNNING]` is a run
someone is in the middle of, and `[FAILED]` is the status most likely to be
misread as finished — it is the record of a halt that still needs a decision.
There is no `--force` and no status argument widening the set: a user who
genuinely wants a `[FAILED]` runbook gone flips its status by hand first, one
visible committed edit. This is narrower than `/task-clean`, which prunes
`[DONE]` and `[SKIP]`; runbooks have no second terminal status.

It commits and pushes by default, with `--no-commit` and `--no-push` to opt out —
the cleanup-command convention rather than the authoring one, for `/task-clean`'s
reason: a deletion left uncommitted is the change most likely to be lost, and the
confirmation gate has already served as the review pass.

An unknown name aborts the whole run before anything is deleted rather than
removing the names it did recognize — a partial deletion from a mistyped list is
the worst outcome available here.

---

### `/runbook-suggest` — the trigger

The suite has one usability problem and it is not in the other four artifacts:
the moment a runbook is worth writing is the moment nobody thinks of it. A design
conversation ends with seven follow-ups, the session closes, and a week later
they are re-derived from scratch — which is exactly what happened before the
reference file was written by hand.

`skills/runbook-suggest/SKILL.md`, and nothing else in the folder; roughly thirty
lines of body, small enough that its cost when loaded is negligible, which
matters for a skill that by design loads on a guess.

**It asks nothing.** No `AskUserQuestion`, no gate, no waiting. It is
auto-triggered, and a question from an auto-triggered skill becomes an
interruption at exactly the wrong moment. It emits one or two lines suggesting
`/runbook-create` — turning the follow-ups into a new runbook, or appending them
to one that already exists — and stops. The suggestion is **generic**: it reads
no file, looks at no index, names no runbook, does not say which runbooks exist,
and does not say whether one is running. `/runbook-create` invoked with no
options is what asks new-versus-append and lists the choices; that gate belongs
entirely to the command the user chose to run.

**The trigger is the description.** Claude Code selects a skill from its
`description`, so the description *is* the mechanism — there is no hook, no
`Stop` handler, and no event registration. The threshold is carried in both the
description and the body, and it is the part that decides whether the skill is
useful or noise: suggest only when the follow-ups would be **lost with the
conversation** — three or more actions, or two or more with an ordering
constraint, or any prompt that depends on decisions not recorded on disk. Never
for a two-step list of simple prompts.

Description, to be adapted at authoring time:

> Suggest creating a runbook. Trigger whenever a conversation produces an
> ordered list of follow-up actions meant for later, separate sessions — the
> tail of an /architect, /product-design or /product-roadmap run, a "next steps"
> or "landing prompts" list, "do these in order" — when there are three or more
> actions, or two or more with ordering, or any that depends on decisions not
> written down. Suggests /runbook-create (or --append) in one line and stops;
> asks nothing. Not for: a single follow-up, a two-step list of simple prompts,
> a task backlog (that is /task-add), or steps to do right now in this session.

The anti-triggers are named explicitly, the way `claude-council`'s description
already does with its "not for factual questions, coding help, debugging"
clause: a single next action; a list of things already done; a checklist the
current session is about to work through; an enumeration inside an explanation;
and a list of tasks that belong in the backlog.

Its fire rate cannot be settled on paper and will not be: the description is
tuned after observing real sessions. That is the accepted method for this
artifact, not an open question — and the fix, if it is noisy, is a narrower
description rather than a suppression flag.

It reads no file, writes no file, proposes once, and never creates a runbook
itself.

## Data and state

The runbook body and the index block. Both are markdown, both are committed, and
the body is the source of truth: `Status:` and `Steps:` in the index are derived
and can be rebuilt by re-reading the body.

Ownership is split **by line**, the same discipline that keeps `FEATURES.md`
safe with two writers:

| Line | Written by | Never touched by |
|---|---|---|
| `Created:`, `Source:`, `Model:`, `Sequencing:`, `Companion:`, `Execution policy:` | `/runbook-create` | `/runbook-run`, `/runbook-prune` |
| `Last step number:` | `/runbook-create`; backfilled in place by whichever of `/runbook-create --append` and `/runbook-prune` writes the body first | `/runbook-run` |
| `Archive:` | `/runbook-prune` | `/runbook-create`, `/runbook-run` |
| a step's title and its ```prompt``` block | `/runbook-create` | `/runbook-run` |
| `Depends on:` and `Needs:` | `/runbook-create` | `/runbook-run` |
| the step marker, `Done:`, `Context:` appendices | `/runbook-run` | `/runbook-create` |
| `## Do not re-propose` | `/runbook-create` | `/runbook-run` |

The two counter-and-archive rows are the suite's later arrivals and the only
ones with more than one writer. `Last step number:` is assigned by the author
and merely *backfilled* by the other two — raised to the highest id present
when a body written before the field existed is first rewritten, and otherwise
advanced only by an append. `Archive:` has exactly one writer, which is what
keeps the rule *an id on `Archive:` counts as `[x]`* readable from one place.

An append writes only new steps, never the `Sequencing:` line; it never edits a
line of an existing step, wherever the new steps land, which is what makes
appending safe during a run.

A prune sits outside the by-line discipline rather than extending it: it does
not edit lines, it **removes whole `[x]` steps**, heading through prompt block.
No line of a surviving step is touched, no step is renumbered, and the only
other lines it writes are the two above plus the index's `Steps:`. That is why
it needs no ownership row of its own for step content — there is no line it
edits, only steps it deletes.

`Context:` is the one field with a shared history: the author writes it as `none`
in the common case, and what accumulates there afterwards belongs to the run.

Commit cadence: one commit per completed step, staging exactly the runbook and
the index and never a catch-all, then a push. `--no-commit` and `--no-push`
follow the repo's usual meaning. The `[~]` marker is deliberately *not*
committed — it is in-run working state, and an interrupted run leaving `[~]` in
the working tree is both the resume signal and the same-tree exception to the
one-run-per-runbook rule. A subagent that commits its own work produces a
separate commit; the runbook commit is bookkeeping and is expected to sit beside
it.

## Interfaces and contracts

```
/runbook-create                          ask: new runbook, or append to which
/runbook-create <name>                   new runbook, material from the conversation
/runbook-create <free-form description>  new runbook, material from the interview
/runbook-create --append <id|name|id-name> [--before <step> | --after <step>]
                                         append steps to that runbook, at the foot
                                         or at that step's position
/runbook-create --append                 append to the runbook this session is running
/runbook-create <args> [--no-commit] [--no-push]

/runbook-run <id|name|id-name>           run from the first selectable step
/runbook-run <name> --from N             begin selection at step N
/runbook-run <name> --to N               stop after step N (inclusive)
/runbook-run <name> --from X --to Y      run steps X through Y, then stop
/runbook-run <name> --only N             run exactly step N, then stop
/runbook-run <name> --steps N            run at most N steps, then stop
/runbook-run <name> --from X --steps N   begin at step X, run at most N steps
/runbook-run <name> --model sonnet       override the header model for this run
/runbook-run <name> --inline             execute the selected steps in this session
/runbook-run <name> --no-commit          write the bookkeeping, commit nothing
/runbook-run <name> --no-push            commit as usual, skip the push
/runbook-run <name> --relay-spawns       force the spawn relay for this run
/runbook-run <name> --unattended         park a step at a question; pre-ask the parked steps in range
/runbook-run <name> --attended           relay and wait, overriding a header `Execution policy: unattended`
/runbook-run <name> --unattended --skip-parked   no pre-ask   (unattended-parking.md)

/runbook-list [<STATUS>]
/runbook-describe <id|name|id-name>      print a compact summary of one runbook
/runbook-prune <id|name|id-name>         remove that runbook's [x] steps, keeping
                                         their ids on the body's Archive: line
/runbook-prune <id|name|id-name> [--no-commit] [--no-push]
/runbook-clean [<id|name|id-name> ...] [--no-commit] [--no-push]
```

`/runbook-prune` takes exactly one runbook and has no step argument and no
`--all`: it prunes every `[x]` step of the runbook it is given. It refuses a
`[RUNNING]` runbook and one carrying a `[~]` step — an interrupted run's body is
not a body to rewrite underneath it — and a runbook with no `[x]` steps says so
and stops. Every other status may be pruned, which is the difference from
`/runbook-clean`: that one takes a status as its default set and deletes whole
runbooks, this one is always named and edits a body.

Every command above that takes `<name>` takes `<id>` or `<id>-<name>` in its
place, resolved by the ordered rule under *The store*.

`--from`, `--to` and `--only` do not weaken dependencies: a selected step whose
`Depends on:` are not all `[x]` stops the run with the unmet dependency named. A
user who completed that work elsewhere marks it `[x]` by hand, which is a
visible, committed act rather than a silent flag.

There is one selection model, not three: `--only N` **is** `--from N --to N`,
and is kept only as the shorthand for the common case. Naming `--only` beside
either bound is an error, as is a `--to` below a `--from`; a bound past the last
step is not, because steps are appended mid-run and the bounds are re-applied
every step. Reaching a `--to` bound is not completion — the index goes back to
`[PENDING]` unless the whole runbook is `[x]`, because a bounded run leaves work
behind by design and `[DONE]` would be a lie.

`--steps N` counts steps executed in this run rather than naming one. It likewise
does not weaken dependencies, is an error beside `--to` or `--only`, and composes
with `--from` — selection begins at step X and at most N steps run from there.
Reaching the count stops the run the way a `--to` bound does: the index goes back
to `[PENDING]` unless the whole runbook is `[x]`. A bounded run is still a run that
ended, so it gives the closing report in step 8 exactly as a
completed one does — as do a stop the user asks for after a step and a failure
halt.

The four result cases, and the fifth row `unattended` adds:

| Result | Action |
|---|---|
| `QUESTIONS FOR USER` | relay, collect the answer, send it to the same subagent, repeat |
| `SPAWN REQUEST` | spawn the child at the orchestrator's own level, wait, tell the same subagent its result file is ready |
| `DONE` + report | mark `[x]`, write `Done:`, propagate facts, update `Steps:`, commit, continue |
| anything else, or a report of failure | mark `[!]`, write `Done:` with the reason, set the index to `[FAILED]` with `Failed at:`, halt, report |
| `QUESTIONS FOR USER`, under `unattended` only — replaces the first row | mark `[P]`, record the question in `Context:`, print it with a number handle, commit, continue ([unattended-parking](./unattended-parking.md)) |

An ambiguous report is a failure, not a success. A report the orchestrator cannot
confidently classify halts the run — the alternative is ticking a step on a
guess, and the whole value of the `Done:` line is that it is true.

The `requires:` graph, using the field from
[shared-phase-engine](./shared-phase-engine.md):

```yaml
# skills/runbook-run/SKILL.md          (none — it is the dependency)
# commands/runbook-create.md
requires: skill:runbook-run
# commands/runbook-list.md
requires: skill:runbook-run
# commands/runbook-describe.md
requires: skill:runbook-run
# commands/runbook-clean.md
requires: skill:runbook-run
# commands/runbook-prune.md
requires: skill:runbook-run
# skills/runbook-suggest/SKILL.md
requires: command:runbook-create
```

`runbook-suggest`'s edge is the one judgment call in that graph: it cites no
shared file and needs no schema, so unlike the others it has no mechanical
dependency. What it has is a proposal that is useless if the command it names is
not installed, and `requires:` exists to stop exactly that — an agent following a
path, or here a command name, that does not resolve. It depends on the command
alone and does not pull the whole suite in.

`runbook-list`'s edge is about vocabulary rather than parsing: the status set and
the index block shape are specified once, in `references/runbook-schema.md`, and
a listing carrying its own copy is the second copy that drifts.
`runbook-describe`'s edge is the same one and then some — it parses the body as
well as the index, so it needs the markers, the `Needs:` values and the `Done:`
line too.

Hard contracts:

- Steps are sequential. Always. The spawn relay is the one stated exception to
  *never two subagents at once*, and a narrow one: the caller is suspended for
  the whole time its child runs, so one agent is working at any moment. It does
  not licence spawning a child while its caller is still working, or two
  children at once.
- The orchestrator writes exactly two files, and reads neither half of a relay.
- A prompt block is never edited by a run.
- No step is ticked before its subagent's result has actually arrived.
- Never two concurrent runs of one runbook.
- No step invokes `/runbook-run`.
- Shipped bodies cite another shipped file by a path relative to themselves,
  never by an absolute install home and never under `docs/`.

All seven artifacts need `name`, `version`, `type`, `description` frontmatter per
[docs/authoring-guide.md](../../../docs/authoring-guide.md), starting at
`version: 0.1.0`. Root `VERSION` moves **per task, not once for the feature**:
the suite lands over seven shipped-artifact tasks, each taking its own minor bump
relative to whatever is in place when it lands, plus a patch bump for the
documentation task that follows them.

## Dependencies

- **Task 125** — the `requires:` frontmatter field and its install-time
  resolution, from [shared-phase-engine](./shared-phase-engine.md). **Every task
  derived from this feature preconditions on it.** Six of the seven artifacts
  declare `requires:`, and without the field they can be installed with their
  dependency absent — a command citing a schema file that is not there, or a
  skill proposing a command that does not exist.
- **Internal ship order**, forced by that graph: `runbook-run` first (it is the
  dependency and ships the two reference files), then `runbook-create`, then
  `runbook-list`, `runbook-describe`, `runbook-clean` and `runbook-prune`, then
  `runbook-suggest` last. This is the same order stated under *The seven shipped
  artifacts*; it is repeated here because this is the section that carries the
  dependency graph forcing it.
- Subagent spawning, with results arriving asynchronously and nesting confirmed
  to depth 3 (verified 2026-08-24). Depth 3 means the orchestrator may itself be
  a subagent, which is what allows a runbook to be driven from a batch parent.

## Open questions

None outstanding. Every question raised while architecting this feature was
settled with the user on 2026-08-24 and is recorded above as a decision: the
depth-4 warning, the header-only `Model:`, per-step re-reading as the
reconciliation mechanism, the one-run-per-runbook rule and its same-tree
exception, most-recent-list selection in conversation mode, the absence of a
`Produces:` field, the prohibition on nested runbooks, the absence of a
`[RUNNING]` staleness signal, `/runbook-clean`'s parity with `/task-clean`, and
tuning `runbook-suggest`'s description after observation rather than before.
