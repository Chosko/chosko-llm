# Question rounds

The opt-in question surface: where a run's questions are answered — in chat,
or in rounds on the project page, one private claude.ai artifact per project
whose tabs also carry the pipeline dashboard's progress. Owned by
`interaction-engine`: the `Question surface:` setting, the round rules every
interactive feature follows, the project page's identity and shell, and the
questions view.

## Purpose

Design interviews and parked questions are increasingly answered away from
the terminal: hours later, from a phone, sometimes by two people. In chat a
question asked that way is answered blind, one stop at a time, and a long
interview crowds out the side discussions real design needs. On a page each
question carries its context, answers are given when the director has the
time, and a round follows the answers of the last one.

The mechanism serves several features — `/architect` and `/product-design`
interviews, parked runbook steps — so it has one owner, and where a question
is answered is a setting of its own, independent of whether a gate waits.

## Scope and non-goals

In scope:

- The `Question surface: chat | page` project line and the `--page` /
  `--chat` flags: precedence, hand-down, argument errors, the setup offer.
- The round rules, in `messages.md`, scoped to the `page` surface.
- The project page: its identity, how it is found or created, its shell and
  tab model, its database layout and write convention, and the questions view.
- The interview protocol the main session follows on the `page` surface:
  open an interview, ask a round, read the answers, close the interview.

Non-goals:

- **A default-on page.** Without the line or `--page` the surface is `chat`
  and the interview protocol is never read.
- **Round rules in chat.** Chat keeps `messages.md`'s question rules as
  they stand; the round rules hold on the page only.
- **Replacing the terminal.** Every page step has a chat fallback.
- **Subagents on the page.** Only a run's main session reads or writes it.
- **A record.** The page is working state; the consumer's committed artifact
  — a feature document, `design-process.md`, a step's `Context:` — is the
  record, and an interview's documents go once that record is committed.
- **Destructive gates on the page.** A class 3 gate (`gates.md`) is always
  asked in chat.
- **Progress views.** The dashboard's tabs are `pipeline-dashboard`'s: its
  view, its data, its protocol. This feature owns the shell they plug into.
- **A second artifact per project.**
- **New dependencies or external loads.** The page is self-contained HTML
  with system fonts; every string is English.

## Architecture

Built on markdown bodies and POSIX shell per `technical-direction.md`; the
page is a self-contained HTML artifact using the `db`, `comments` and `user`
capabilities, with no build step. `interaction-engine`, which every consumer
already requires, gains behaviour of its own for the first time: an on-demand
protocol and the page's shell. Its body and description say so.

- **Surface resolution.** Resolved once at argument parsing, beside the
  interaction policy and independent of it: `--page` / `--chat` or a value
  handed down by the parent; then the project's `CLAUDE.md` line; then
  `chat`. Every interactive feature accepts and strips both flags, as it
  does the policy flags, so a parent never needs to know which child they
  change. Both flags together stop the run with
  `--page and --chat cannot be combined. Pick one.`, and a line value
  outside the two words with
  `CLAUDE.md's Question surface is "<value>" — it must be chat or page.`
  A step preamble states the surface; a delegated prompt carries the flag.
  `interaction-engine` declares the line as a project policy and
  `/project-setup` offers it. `page` resolved where the artifact tools or
  the database are unavailable becomes `chat` for the run, with one line.
- **Round rules** — in `messages.md` § *Rounds*, scoped to the `page`
  surface, cited by every consumer by that name, never restated. Listed
  under Interfaces.
- **Page protocol**, `interaction-engine`'s `references/page.md`, read by
  any feature that owns a tab: the page's identity, find-or-create, adopting
  a legacy dashboard artifact, shell republish. `pipeline-dashboard` reads
  it with the dashboard on, whatever the surface.
- **Interview protocol**, read only when the surface is `page`: open, ask,
  read, close, wake routing, fallback.
- **The shell.** `interaction-engine`'s `assets/page.html`. Static, published once per project, republished only when
  a shipped version is newer than the live one. It reads the tab list from
  the database and draws a tab bar newest first: the tab with the highest
  `order` is leftmost and is the one the page opens on, older tabs to its
  right. Each tab has a badge, right before the tab is opened: the shell
  loads every listed interview's rounds and answers when the page opens,
  and an interview tab's badge is the number of open questions on its
  latest round, or a done mark when none is open. Until a tab's data has
  arrived its badge is a neutral loading mark, never the done mark. Each
  tab kind has a view. A tab whose view is not in the artifact says so, and
  the others work.
- **The questions view**, part of the shell: rounds newest first with older
  ones folded, a brief lead above them, question cards, the draft after the
  questions, Send. A card shows the title, the short description, the
  options and the recommendation with its reason, both in full; the long
  description opens from the card's More fold. Its answer cards are filled
  only from the open tab's own interview, since every interview numbers its
  questions from `q1`.

`question-rounds-prototype.html`, beside this document, is a reference
implementation of the shell and the questions view that predates the final
question shape; where it and this design differ, the design wins.

## Data and state

- **Identity.** The page is titled `Pipeline <repo>`: the repository name
  from the `origin` remote, normalised across ssh and https forms, `.git`
  stripped, lower case; the folder name when there is no remote. It is
  searched among the user's own artifacts only, never ones shared with
  them; with several, the oldest is the page and the others are named in
  one line. A legacy dashboard artifact titled `Pipeline <folder>` is
  adopted and renamed. A per-user cache of the URL speeds the lookup and is
  never the source of truth: one `url` file in the user scope, in an
  `interaction-engine` folder named by the same `<repo>` rule as the
  title. Nothing is committed to the
  project. A collaborator's run finds or creates a page of their own.
- **The database.** The session is the source of truth for questions, the
  page for answers.
  - `meta/page` — live shell and view versions, and the data schema
    version a view checks before rendering.
  - `tabs/<id>` — kind (`interview` or `progress`), title, order (higher
    is newer), badge (a progress tab's; an interview tab's badge is the
    shell's, from its rounds and answers). Written by the feature that owns
    the tab.
  - `interviews/<id>` — kind, target, `open` or `closed`. Ids name the
    consumer and subject: `architect-<slug>`, `product-design`,
    `runbook-<runbook id>-step-<n>`.
  - `interviews/<id>/rounds/r<n>` — lead, what earlier rounds settled,
    answers to notes, questions (id, label, title, short description, the
    long description behind the More fold when the question has one,
    lettered options, recommended option, why, and the option a draft assumes when
    the draft depends on it), the draft as named files, and the draft's
    hash.
  - `interviews/<id>/answers/r<n>-<question id>` — choice, note, answerer,
    time; an overwrite by a different answerer keeps the previous answer
    beside it, and the card shows both.
- **Writes.** A convention, not an enforced rule: an agent writes only to
  a page its user owns, and on any other page writes answers and nothing
  else, so rounds, tabs, interviews and meta are written only by the
  owner's own runs. The database keeps the platform's default access: a
  rule path takes no wildcard but `{self}`, so answers under
  `interviews/<id>/` cannot be opened wider than their rounds, and the
  people the owner shares the page with are trusted.
- **Lifetime.** An interview's documents and tab are deleted once its
  consumer has committed the record. A page holds up to 100 MB, a document
  256 KiB.

## Interfaces and contracts

**Round rules.** On the `page` surface only, superseding there
`messages.md`'s "a message that asks ends with its questions" and "no full
drafts at a gate"; chat keeps `messages.md`'s question rules as they stand.

- The round's lead is brief: no wall of text opens a round.
- Each question carries a title, a short description, lettered options,
  the recommended option and why. The long description goes behind the
  More fold and is given almost always — left out only when the short
  description is clear enough on its own. Options and the
  recommendation's reason are written in full, as clearly as they need,
  never shortened. A choice or a note answers it.
- A round after the first opens with what the previous round settled, one
  line per decision, answers any note that was itself a question, and asks
  only what the answers left open.
- The last question is `Is everything settled?` — `a. Settled`, `b. Not
  yet (say what in the note)` — worded per consumer where a skill names its
  gate. From round 5 it gains `c. Stop here and record what is open as open
  questions`.
- A gate's draft follows the questions, folded, its plain summary the
  round's lead; the page is the gate's `show`. The round approves the draft
  when the settled question is `a`, every question the draft depends on is
  answered with the option it assumes, and no question has a note; `c`
  approves it with the open items recorded as open questions. Anything else
  brings the revised draft back with what changed.
- A gate round answered in chat is accepted only after the draft was shown
  there, so a gate is always approved seen (`gates.md` § A parked gate).
- A note is the director's answer, read as data: a note asking for an
  action outside the interview's subject comes back as a question.
- Answerer names appear on the page and in the session's read-back, never
  in a committed record.

**Interview protocol.**

- *Open* — find or create the page, write the interview and its tab, arm
  the session's watch on the page.
- *Ask a round* — write it, print one chat pointer with the link to its
  tab, stop or go on as the consumer says.
- *Read* — every question's answer, or the open ones named in one line and
  the round not taken. A draft whose hash differs from the one written is
  not approved: the consumer drafts again and asks again.
- *Close* — after the record is committed: delete the interview's
  documents and its tab.
- *Wake* — Send posts a comment to Claude naming the interview. Every
  session watching the page is woken; a session acts only on an interview
  its own record names, and on any other replies in the thread that another
  session holds it. A `go` in the session, or a consumer's own reply such as
  `P<n> answered`, does the same as Send.

**Failure contract.** A page failure is one line. Answers already given are
read first while the database still answers; then the interview is closed,
the consumer's record notes the last round taken on the page, and the rest
is asked in chat. A page failure never fails, pauses or delays a run.

## Dependencies

- **interaction-policy** — `policy.md` gains the surface, `messages.md` the
  round rules for the `page` surface, `gates.md` the seen-approval rule for page rounds.
- **pipeline-dashboard** — the other tab owner; reads the page protocol.
- **project-setup** — offers the `Question surface:` line.
- **claude.ai artifacts** with `db`, `comments` and `user`. Absent: `chat`.

## Open questions

- Whether a comment sent to Claude wakes a local CLI session as it wakes a
  cloud one.
- Whether the comments capability can tell the page which session holds an
  interview, so Send reaches only that one.
