# Orchestrate mode

`/orchestrate-mode` switches a conversation into a mode where the session
never edits code itself: every change request becomes a batch of subagents,
one per area of the code, each owning disjoint files, briefed from the
navigation layer and a per-area handoff file, reporting back in a few lines.
The orchestrating session stays small — it reads the navigation layer and
the agents' reports, never source or transcripts — and checks the work in
as one commit per area at the end. A project can also switch it on for
every top-level conversation with the opt-in `CLAUDE.md` line
`Orchestrate mode policy: on`. Nothing in it names a project, an engine or a
script.

## Purpose

A long working session on one codebase burns its context on source reads
and edit loops, and by the third change request it has lost the decisions of
the first. Delegating each request to fresh agents keeps the coordinating
session cheap and its memory clean — small enough to last a whole evening of
iterations — but only if the agents do not collide on
shared files, do not repeat what the owner already rejected, and do not
start from zero each time. The mode supplies the three things that make
delegation safe: a split by file ownership, a handoff file per area that
carries the owner's rules and rejected ideas across agents, and a brief with
a fixed shape and a fixed discipline for shared files.

## Scope and non-goals

In scope: switching the mode on and off; the orchestrator's read and act
limits; splitting a request into areas; the handoff files; the brief; the
launch rules; the after-batch check and report; the check-in; agent models;
the failures table and NEVER list; the boundary with the pipeline's other
commands; what `/session-save` and `/session-resume` learn.

Deliberately out:

- **Project specifics.** No engine, scene, renderer or game names; no
  recipe for driving a particular single-instance tool — that lives in the
  project's own `CLAUDE.md` or context layer.
- **A check script.** No `compile-check.sh` or other shipped script; the
  project's own quick check is used.
- **VCS discussion.** The check-in rule is one commit per area, one at a
  time, at the end; nothing more about version control.
- **Documentation sync.** No `/proto-sync` and no replacement for it;
  follow-ups catch the documentation updates a batch makes necessary.
- **Changing how pipeline commands work.** The mode changes only how work
  runs (below); it never merges with `/quick-implement` and never routes
  every pipeline command through areas.
- **A Stop hook or any enforcement outside the conversation.**

## Architecture

Built on the repo's existing shape per `technical-direction.md`: a markdown
skill whose runtime is Claude Code and its subagent spawning.
`skills/orchestrate-mode/` holds `SKILL.md` and supporting files read on
demand — the brief template, the handoff schema, the failures table, and
the notice for files tracked under `pending/`.
The "is the mode on?" check lives once, in `interaction-engine`.

### The mode

- `/orchestrate-mode` turns it on; `/orchestrate-mode <notes>` turns it on
  and treats the notes as the first request; `/orchestrate-mode --off`
  turns it off. Each confirms in one line.
- The opt-in `CLAUDE.md` line `Orchestrate mode policy: on` also switches
  it on for every top-level conversation of the project, confirmed in one
  line at the conversation's first message the mode applies to. Absent or
  `off`, the mode starts off. `/project-setup` offers the line, off by
  default.
- Conversation-scoped: it holds until `--off` or the conversation ends.
  `--off` holds for the rest of the conversation, line or not. A context
  summary carries the line `orchestrator mode: on — handoffs in
  .claude/sessions/pending/<id>/`, or `orchestrator mode: off` after a
  `--off`, so the state and the conversation's pending folder survive
  compaction and a `--off` is not undone by reading the `CLAUDE.md` line
  again.
- The line reaches top-level conversations only, never a subagent: an area
  agent, a conversation subagent, a runbook step agent or a delegated
  `/task-implement` agent reads the same `CLAUDE.md` and is still not in the
  mode. A session another session starts as its own top-level conversation
  is not a subagent.
- While on, every request for a code, asset or scene change is a batch,
  whatever its size. A question is answered inline from the context files
  and earlier reports and spawns nothing. A request with no actionable note
  gets a one-line "nothing to act on" and the orchestrator waits. Other
  commands run as usual, within the boundary below.

### The orchestrator's limits

It reads only `CLAUDE.md`, `.claude/context/INDEX.md` and the context files
of the areas a request touches — no source files, no domain feature files,
no agent transcripts, no session files. It never edits code, never drives an
editor or other single-instance tool, and never reads a transcript. It asks
the user only when two readings of a note lead to different code.

### Splitting into areas

An area owns a disjoint set of files, or named regions of a shared file
(functions, or `#region` blocks), found from the context files. Two notes
needing the same region are one area, worked in sequence. A note the
orchestrator cannot place, or reads two ways, goes to the user while the
other areas launch.

### Handoff files

One per area, at `.claude/sessions/pending/<id>/agent-<area>.md` for the
whole conversation, before and after any `/session-save`. `<id>` is the
conversation id, `YYYY-MM-DD-HHMM-<4 random lowercase alphanumerics>`,
picked from one clock read when the mode turns on, so two orchestrated
conversations on one machine never share a folder. The folder is
git-ignored: the orchestrator writes `.claude/sessions/pending/.gitignore`
holding `*` when it is missing, and never edits the project's own
`.gitignore`, so it works in every repo with no setup step and two machines
never clash on tracked handoffs. When `git ls-files` finds tracked files
under `pending/`, the orchestrator only names the command that untracks
them, from a supporting file read only in that case, and never runs it.

A folder's modification time, and that of its files, is its only sign of
life: the orchestrator touches its folder when the mode turns on, when the
mode is re-confirmed after compaction, at every batch launch and at every
check-in, and each agent's handoff write refreshes it too. When the mode
turns on, and in `/session-save`, one shell command sweeps every other
pending folder holding nothing modified in the last 14 days — the same
window as `/session-resume`'s staleness flag — and reports a count, only
when it is above zero; nothing is listed, read or asked. A conversation that
resumed from a session with saved handoffs seeds its pending folder from
them with plain `cp` (fresh times, so a seeded folder is not born stale),
never reading them and keeping any area that already has a pending file.

The agent reads its handoff first and rewrites it at the end of each task: current state
only, no history, under about 120 lines, written for a reader with no
context. Contents: the files and functions the area owns; constants and
their values; rules the owner set; the rejected-by-owner list (always kept,
never retried); the verification recipe that works; pitfalls. A retiring
agent — one whose context has grown large, typically after two or three
tasks — writes its handoff before it is dropped. A missing or stale handoff is
rebuilt from the owned code by the next agent for that area.

### The brief

Fixed order:

1. read `CLAUDE.md`, with orchestrate mode off for this agent whatever
   `CLAUDE.md` says;
2. the handoff path to read first and rewrite last;
3. the owner's note, verbatim;
4. constraints from earlier owner decisions;
5. what is off limits — other areas' files and regions, and the
   single-instance tool unless this agent owns it;
6. shared-file discipline — small exact-string edits only, never a
   whole-file write over an existing file, never a stream edit of a whole
   file, on a failed edit re-read and retry, stay inside the owned region;
7. the project's own quick check;
8. the report shape — a few lines: what changed, constants old → new, files
   and functions touched, anything guessed.

The orchestrator relays a report's substance, never the transcript.

### Launch

Independent areas launch in one message, in parallel; areas sharing a
region are serialised; at most one agent per batch owns a single-instance
tool. Models: `opus` by default, `fable` only for genuinely hard work, with
the brief saying why; `--model` overrides for the batch.

### After the batch

The orchestrator runs the project's quick check once. Proof captures
(screenshots, recordings) are made only when the owner is away or asks;
with the owner present, the quick check is the check and the owner looks.
It then reports per the
interaction policy's soft length: outcome first, one bullet per area,
decisions needed flagged. When successive batches converge, it asks once
whether to iterate or check in.

### Check-in

One commit per area, made one at a time, at the end. Only the orchestrator
stages and commits; parallel agents never touch git's index. A shared file
rides with the area that changed it most. Then `/session-save`, which
commits a snapshot copy of the pending handoffs into the session's folder.
Checking in on the user's word is a confirmation gate (class 1), so under
`unattended` it passes on its own.

### Failures and NEVER

| Situation | Orchestrator does |
|---|---|
| An agent reports a check failure it cannot fix | Stop the batch; report the failure and the agent's diagnosis; launch nothing until the owner decides. |
| Two agents need the same region | Serialise them: the second launches when the first has reported and its handoff is rewritten. |
| The single-instance tool is mid-reload or busy | Wait; never relaunch blindly. |
| An agent asks for a permission the orchestrator's session denied | Refuse; surface the request to the owner. |
| An agent's edit keeps failing on a shared file | The agent re-reads the region and retries; after that it reports the exact string it could not match and stops. |
| A handoff is missing or stale | The agent rebuilds it from the code regions its area owns, then continues. |

NEVER:

- edit code, drive the single-instance tool, sample captures or read a
  transcript from the orchestrator;
- read a source file from the orchestrator — ask an agent;
- launch two agents that write the same file region;
- let two agents own the single-instance tool at once;
- write over an existing file, or stream-edit a whole file, from an area
  agent;
- chain sleeps while waiting for the single-instance tool;
- retry something on the handoff's rejected list;
- check in a catch-all, temp or noise files, or the session folder unless
  the owner asks;
- read, list or delete another conversation's pending folder — the sweep
  alone removes stale ones;
- spawn an agent for a note that is a question.

### Boundary with other commands (Option 3)

The mode changes only how work runs:

- **Areas** apply to free-form change requests and to `/quick-implement`'s
  implementation step and `--review` fixes, nowhere else: the orchestrator
  routes each review finding to the area owning the file it cites, and that
  area's agent triages and applies it.
- **Pipeline commands keep their own delegation**, switched on by default
  under the mode: `/task-implement` runs with `--agents` even for one task;
  `/runbook-run` is unchanged, since it already runs each step in a fresh
  subagent.
- **Conversations** — `/task-add`, `/architect`, `/pipeline-revise`,
  `/quick-implement`'s spec phase — run in one fresh subagent, and the
  orchestrator relays its questions.
- **Each command keeps its commit rule.** `/quick-implement` under the mode
  still makes one commit; its areas do not commit separately.
  `/objective-run` does not split rounds into areas.
- **The check** a command makes to know the mode is on — the
  `/orchestrate-mode` switch, the `Orchestrate mode policy:` line and the
  summary line — is stated once, in `interaction-engine` (a reference beside
  `policy.md`, `gates.md` and `messages.md`), which declares the line, and
  every affected command cites it.

### Session commands

`/session-save` is the only thing that makes handoffs permanent: it copies
the conversation's pending handoffs into the new session's folder
`<session-file-stem>/` and stages the copies with the session file, leaving
the pending files in place and earlier saves' folders alone; superseding a
resumed session file removes that file's folder with it. It takes the
pending folder from the summary line or the mode-on confirmation, never by
listing `pending/`, and runs the sweep. `/session-resume` and
`/session-describe` list the areas found in the session's folder; the
resumed orchestrator copies them into its own pending folder.

## Data and state

- **Area handoffs** — `.claude/sessions/pending/<id>/agent-<area>.md`,
  git-ignored by `.claude/sessions/pending/.gitignore`; current state of one
  area, rewritten by its agent; its modification time is the folder's sign
  of life. `/session-save` commits a snapshot copy at
  `.claude/sessions/<stem>/agent-<area>.md`.
- **The mode flag** — in the conversation, re-stated in a context summary
  as `orchestrator mode: on — handoffs in .claude/sessions/pending/<id>/` or
  `orchestrator mode: off`; its starting value
  for a top-level conversation comes from the project's `CLAUDE.md` line
  `Orchestrate mode policy: on`. No other file.
- **In memory only:** the area split, the batch's reports, the convergence
  count.

## Interfaces and contracts

```
/orchestrate-mode [<notes>] [--model <m>]   on; notes are the first batch
/orchestrate-mode --off                      off for the rest of the conversation
Orchestrate mode policy: on|off              (CLAUDE.md) on by default in every top-level conversation; absent = off
orchestrator mode: on — handoffs in .claude/sessions/pending/<id>/
                                             (context summary) the mode and its folder survive compaction
orchestrator mode: off                       (context summary) a --off survives compaction
```

Agent contract: read the handoff first, stay in the area, follow the
shared-file discipline, run the quick check, rewrite the handoff, return the
report shape. Failure contract: per the failures table above; a batch with a
failed quick check commits nothing.

## Dependencies

- [interaction-policy](./interaction-policy.md) — `interaction-engine`,
  which holds the mode check; gate classes for the check-in; the report and
  question rules.
- [session-continuity](./session-continuity.md) and
  [session-readers](./session-readers.md) — the store the handoffs live in,
  and the commands that snapshot and list them.
- [quick-implement](./quick-implement.md) — the implementation step the
  mode splits.
- [task-implement-launcher](./task-implement-launcher.md) — the `--agents`
  delegation switched on by default.
- [objective-run](./objective-run.md) — exempt from area splitting.

