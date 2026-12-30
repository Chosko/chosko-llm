# Pipeline dashboard

An opt-in global skill that, while a pipeline run with the dashboard switched
on is in progress, keeps a private claude.ai Artifact page showing the
project's progress — milestone, runbook steps, tasks, features — live, and
shows on it any question waiting for the user's answer; plus a compact text
snapshot whenever the user asks how things stand. Bundled with it: the
protocol the orchestrating session follows, the page template, a generator
that turns the project's indexes into the page's data, and the text renderer.

## Purpose

A `/runbook-run` or a multi-task `/task-implement` runs for hours, mostly
unattended, and its state is scattered across `TASKS.md`, `RUNBOOKS.md`, a
runbook body and `FEATURES.md`. The director wants to glance at a phone and
see where the run is, and — the costly case — to notice at once that the run
is blocked on a question only they can answer. A live Artifact page is the
one surface reachable from anywhere. The dashboard itself takes no input:
questions are answered in the terminal or, on the `page` question surface,
on their own tabs of the same artifact ([question-rounds](./question-rounds.md)).

The prototype built for one project was approved as a design; this feature
generalises it so every value comes from the project's own indexes. Keeping
the page live costs tokens on every event, so a project opts in; a project
that does not pays nothing.

## Scope and non-goals

In scope:

- The skill body: activation, the opt-in line's values, the text snapshot on
  request, and the pointer to the protocol.
- The protocol, in a supporting file: ownership, ordering, refresh triggers,
  watcher, publish, pending question, chat lines, degradation.
- The generator (data for the page, and the text snapshot) and the page.
- A progress tab per runbook and one for task runs, on the project page
  that question-rounds identifies, with each tab's data in the page's
  database.
- A per-user cache of the page's link, in the user scope.
- The opt-in: a `CLAUDE.md` line, offered by `/project-setup`, and an
  override flag pair on `runbook-run` and `task-implement`, each of which
  resolves the opt-in and names the skill only when on (§ Opt-in in the
  orchestrators).

Non-goals:

- **A default-on dashboard.** Without the clause or the flag, the
  orchestrators behave exactly as without the skill, and the protocol file is
  never read.
- **Input in a progress tab.** A progress tab never takes input; answers are
  typed in the terminal or given on a question tab, which question-rounds
  owns.
- **Split panes or terminal side panels.** Tried and rejected by the user.
- **Printing the text snapshot on every event.** Only on request.
- **Writing in the working tree.** No state, no generated file, no commit in
  the project.
- **Subagents publishing.** Only the orchestrating session owns the
  dashboard.
- **A second artifact for the same project**, on any machine: the
  dashboard's tabs live on the project page.
- **Hard dependency.** The orchestrators name the skill; without it they
  print one line and run as with the dashboard off.
- **A localised interface.** Every user-visible string is English.
- **New dependencies.** No jq or Python; the page loads only Google Fonts.

## Architecture

Built on bash and awk per `technical-direction.md` (no jq, git-bash on
Windows); the view is a self-contained HTML file on the project page,
fed by its tab's documents in the page's database.
The skill is a skill-kind feature with supporting files
(`.claude/context/features.md`), installed globally like the rest of the
pipeline.

### Skill body — `skill:pipeline-dashboard`

Short, and the only part read when the dashboard is off.

- **Activation.** The `description` makes it load only when the user
  explicitly asks for an overview of the pipeline's progress ("how far along
  is the pipeline", "pipeline status", "show the dashboard"), never on a
  question about one task, feature or step, nor on git, CI or build status. A
  run with the dashboard on reaches it through the orchestrator's own line,
  not through the description. It is one of the auto-trigger skills, with
  their description budget.
- **The opt-in line.** The skill declares `Pipeline dashboard policy` as a
  project-policy and states its values: `on` opts the project in; `off`, any
  other value or no line leaves it out. It never resolves the opt-in itself:
  the orchestrators do, and name the skill only when the result is on.
- **Text snapshot.** On a request for that overview, whatever the opt-in.
- **Pointer.** When named for a run, read the protocol file and follow it
  for the run.

### Protocol — `references/protocol.md`

Read only when the dashboard resolves on; the orchestrating session follows it.

- **Ownership.** Only the main session regenerates and publishes; a
  subagent never writes the dashboard's state or calls the Artifact tool,
  and an orchestrator that is itself a subagent follows the protocol no more
  than its steps do.
  Subagents still change the indexes, and the main session sees those
  changes through the watcher.
- **Ordering.** Regenerate only after every status marker of the event is
  written — task status, step mark, `RUNBOOKS.md`, a feature's `Status:` in
  `FEATURES.md` — so the page never shows
  a state the files have already left.
- **Refresh triggers.** Run start and run end (a failure stop included);
  every task status change, seen by the watcher; every runbook step
  transition; a question for the user, and again once answered; a request.
  After each update, one short line in chat naming what changed
  ("Dashboard updated: task 221 started."), with no version or URL except on
  the first publish, which gives the link.
- **Watcher.** The Monitor tool (deferred, loaded by ToolSearch) runs a
  10-second snapshot of every task status in `TASKS.md` and emits one line
  per change; each line is an event. Monitors expire after 30 minutes: re-armed
  while the run is active, with one short line only when re-arming after a
  gap.
- **Publishing.** The dashboard follows question-rounds' page protocol: it
  finds or creates the project page, adopting a legacy one, adds its view
  file to the artifact when missing, and on each update writes its tab's
  data document. The page is republished only when a shipped file is newer
  than the live one.
- **Degradation.** Generator error, a write or publish refused, Monitor or
  Artifact tool unavailable: one warning line, and the run continues
  untouched — the dashboard never blocks or slows the pipeline.

### Generator

A bundled script; one awk pass over the indexes. It prints a tab's data,
which the main session writes to the page's database, or with a text flag
prints the text snapshot from the same model, so
the two views can never disagree. Fast on git-bash: a single awk process,
file existence tested inside awk. Every index may be absent; the generator
emits whatever exists and marks what it could not read, which the page
shows as such rather than as zero progress.

### Page

The progress view: a file the dashboard adds to the project page, which the
page's shell loads for a `progress` tab. The approved prototype's design,
made generic: English UI, the "mixing desk"
look (Familjen Grotesk, IBM Plex Sans, IBM Plex Mono from Google Fonts),
colour tokens on `:root` with the dark variant under
`prefers-color-scheme` guarded by `:root:not([data-theme="light"])` and
repeated under `[data-theme="dark"]`; done green, running amber with a pulse
(off under `prefers-reduced-motion`), todo grey, failed red. Sections, top to
bottom: header (eyebrow `<project> · milestone <id>`, h1
`Progress <milestone>`, a subtitle derived from the data); the pending
banner; three VU meters ("Runbook steps", "<milestone> tasks done" with
segments capped near 47, "<milestone> features closed"); the "In progress"
box; the "Runbook tracklist" (per step: number, feature or label, task range
and d/t, one square per task with a `#id title — STATUS` tooltip and
PARTIAL / INCORRECT / STALE in red, status chip, `Done:` line); legend;
footer "Updated <generated> · data from TASKS.md, FEATURES.md and the
runbook". Phone width with a 16 px gutter and no horizontal scroll; the DOM
is built with `textContent`, never `innerHTML` from data. Without a milestone
the eyebrow and h1 name the project and the meters drop the milestone label.

The pending modal: where, title, question, options with the recommended one
highlighted and marked "(recommended)", "Why I recommend it: …", and
"Answer in the Claude Code terminal with the option's letter". It opens by
itself once per question id (remembered in `localStorage` inside
try/catch), reopens from the banner, closes on button, backdrop or Esc, with
focus moved in and restored.

### Text snapshot

On a request for the overview in chat: a compact code block — header, step
and task bars, the last two done steps and every remaining one with a mini
bar per step, the running task under its step, the last three tasks done.

### Opt-in in the orchestrators and in `/project-setup`

`runbook-run` and `task-implement` each own their `--dashboard` and
`--no-dashboard` flags and resolve the opt-in at argument parsing:
`--dashboard` on, `--no-dashboard` off, both refused, neither → on only when
the project's `CLAUDE.md` carries `Pipeline dashboard policy: on`. When on,
the main session follows `pipeline-dashboard`, whose refreshes and chat
lines sit outside the body's output rules and whose run-end refresh comes
before the closing report (in `task-implement`, after feature completion); when the skill is
not installed, one line and off. A delegated agent, any subagent and a
`/task-implement` a runbook step launched, `--inline` included, resolve no
dashboard. `/project-setup` offers the line among its choices, with
`off` as the default, and writes `Pipeline dashboard policy: on` into the
project's `CLAUDE.md` on `on`.

## Data and state

- **The project's indexes** — the source of truth for every value shown;
  read on each regeneration, never written.
  - Milestone: the `[ACTIVE]` block of `.claude/PLAN.md` — id, title,
    `Features:`. None (no plan, or no active block): scope is every task.
  - Features: each listed feature's `Status:` and `Tasks:` from
    `FEATURES.md`.
  - Tasks: the milestone's tasks `{id, title, status, feature}` from
    `TASKS.md`; an id absent there but present in the task archive counts
    DONE.
  - Runbook: the first `[RUNNING]` block of `RUNBOOKS.md`, else the last —
    name, status, and from its body the steps `## [m] <n>. <title>` with
    their `Done:` line, up to `## Do not re-propose`. A step's tasks come from
    `(task N)` / `(tasks N–M)` in its title, else from the tasks whose
    `Feature:` is the feature slug the title names.
  - Units in flight: the worktree registry, `worktrees/<unit>/HEAD` under the
    common git dir, probed per shown task and per step without a git call; a
    `wt/task-<N>` entry renders the task `IN PROGRESS`, a
    `wt/runbook-<id>-step-<n>` entry the step running
    ([worktree-isolation](./worktree-isolation.md)).
- **The opt-in** — the `Pipeline dashboard policy: on` line in the project's
  `CLAUDE.md`, read at run start; a run flag overrides it for that run only.
- **The data model** (generated, never hand-written): `milestone`,
  `features`, `tasks`, `runbook`, `pending`, `generated` (local timestamp),
  plus the project label and the list of indexes that could not be read.
- **Per-user cache**, in `${CLAUDE_HOME:-$HOME/.claude}/pipeline-dashboard/<slug>/`
  — the user scope, as the home-path guard's rule for state living in the
  user scope by design allows: `url`, the project page's link, never trusted
  over the page's identity. The slug comes from the `origin` remote
  (`<owner>-<repo>`, lower case), else the repository folder's name.
- **The artifact** — the project page, one per project, identified per
  question-rounds (`Pipeline <repo>`); an artifact titled `Pipeline
  <folder>` is adopted and renamed on first use. The dashboard owns its
  tabs on it: `progress-runbook-<id>` per runbook, so runbooks never share
  a view, and `progress-tasks` for task runs. Each tab's data and its
  pending question are documents in the page's database.

## Interfaces and contracts

- **Update.** On first use in a session the page protocol finds or creates
  the project page, and the dashboard adds its view file when the artifact
  lacks it. Each update writes the tab's data document. A write or publish
  that is refused is one warning line.
- **Pending question.** Written by the orchestrator, in English, as a
  document of the tab when a question waits for the user and is not a
  parked step's round on the `page` surface; cleared to `null` once
  answered:
  `{"id", "where", "title", "question", "options": [{"key", "text"}], "recommended", "why"}`,
  `id` stable and unique per question (e.g. `step5-task150-q1`).
- **Generator.** Run from the project root; prints the tab's data, or prints the text snapshot with its text flag; exit 0 with a
  partial model when indexes are missing; a non-zero exit only when it cannot
  write at all.
- **Chat lines.** One per update, English, naming the change; the link
  only on the first update of a session or when asked.
- **Failure contract.** No dashboard failure ever fails, pauses or delays a
  run; no data is invented — unreadable sources are named on the page.

## Dependencies

- [question-rounds](./question-rounds.md) — the project page's identity, its page protocol and
  shell; [parked-step-rounds](./parked-step-rounds.md) — the move onto the
  page and the row link to a parked step's question tab.
- **Artifact tools** (claude.ai): publish, list, database. Absent → one warning,
  and the run goes on as if the dashboard were off; the text snapshot on
  request still works.
- **Monitor tool** (deferred): the status watcher. Absent → one warning, and
  the run goes on as if the dashboard were off.
- **`/project-setup`**: offers the opt-in and writes the `CLAUDE.md` line.
- **runbook-suite**, **task-archive**, **production-plan**, **backlog
  ordering**: the formats read (`RUNBOOKS.md` blocks and step markers, the
  archive rule, the `PLAN.md` block, `TASKS.md` blocks and `Feature:`).
- **unattended-parking**: a parked question is a pending question when the
  orchestrator relays it.
- **session-statusline**: none at run time; both read the same indexes with
  separate code (copy-on-install shares none), and their scopes differ — the
  status line follows the runbook, the dashboard the active milestone.
- **Google Fonts**, for the page's three families.
