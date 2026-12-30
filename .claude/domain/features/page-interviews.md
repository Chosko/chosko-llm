# Page interviews

`/architect` and `/product-design` asking their questions in rounds on the
project page when the surface resolves to `page`: the clarify
and design questions, the split and confirmation gates with their drafts,
and the phase-done gates, each a round, resumable from the record each skill
already keeps.

## Purpose

These two skills are the pipeline's interviews: many questions, real
judgement, and drafts the director must see before anything is written.
A design interview runs to several rounds and dozens of questions over days,
sometimes with two answerers, which chat carries poorly. This feature gives
both skills a page mode on the engine `question-rounds` provides.

## Scope and non-goals

In scope:

- `/architect`: PHASE 1's questions, PHASE 2's design questions, the split
  gate, a council offer, and the Confirm gate with its draft, as rounds of
  the interview `architect-<target slug>`.
- `/architect amend`: its one gate as one round carrying its draft.
- `/product-design`: each phase's questions and its "the user decides when
  this phase is done" gate as rounds of the interview `product-design`, and
  the documents it writes back shown as drafts; `amend` as for `/architect`.
- Resuming from each skill's existing record.
- Two interview rules: a research digest committed
  mid-interview turns into proposals the next round offers to confirm or
  reject; a reference in the brief is never presented as a decision.

Non-goals:

- **PHASE 0 asks on the page.** `/architect`'s iterate guard and
  interrupted-session ask, and `/product-design`'s resume menu, decide
  whether the run goes on at all; they stay in chat.
- **Parked runbook steps** — `parked-step-rounds`.
- **The other pipeline skills.** `/product-roadmap`, `/production-plan`,
  `/task-add` and the rest keep chat until a run of theirs shows the need.
- **Parking.** Neither skill can park; the page does not change that.

## Architecture

Built on markdown bodies per `technical-direction.md`, on `question-rounds`.
Each skill resolves the surface at argument parsing and, when it is `page`,
reads the engine's interview protocol before its first round.

- **`/architect`.** Where the body asks — PHASE 1, PHASE 2's steps 1–5, the
  council offer, Confirm — the questions of one stop form one round. The
  Confirm round's lead is the gate's plain summary, its draft every
  document PHASE 3 would write, and its approval follows the engine's rule.
  PHASE 3 writes the approved draft as it stands, never drafting again;
  approved under the round-5 `c`, the open items become the documents'
  Open questions.
- **`/product-design`.** Each phase's interview runs as rounds; the
  phase-done gate is the round's settled question, worded for the phase
  ("Is the technical direction complete?"). A document the phase writes
  back goes on the page as the round's draft. PHASE 6 asks platform-level
  choices with alternatives, never stating one as fixed because the brief
  lists it as reference material. A research digest committed under
  `.claude/domain/researches/` during the interview becomes the next
  round's proposals, each to confirm or reject.
- **Under `unattended`.** Both skills stop where a design gate waits; with
  the page, the stop publishes the round first, so the questions are
  answerable from the phone and the next run reads them.

## Data and state

- **`/architect`**'s progress marker
  (`.claude/domain/features/<slug>.architect-progress.md`) records the page
  URL, the interview id and the latest round, beside what it records today.
  PHASE 3 clears the marker and closes the interview after the commit.
- **`/product-design`**'s `design-process.md` *Current stage* records the
  page URL, the interview id and the latest round while a phase waits on
  the page. The interview closes when the run's last phase is committed.
- The rounds and answers live on the page, per `question-rounds`; neither
  skill keeps them elsewhere. The decisions they produce are written to the
  documents and records above, as today.

## Interfaces and contracts

- **Resume.** A run that finds the record pointing at an open interview
  reads the latest round's answers before anything else: all answered, it
  carries on from them; some open, it names them and stops.
- **Approval.** A Confirm or write-back round approves its draft only under
  the engine's rule; anything else brings the revised draft back.
- **Fallback.** A page failure moves the run to chat for the rest of the
  run, per the engine: the interview is closed and the record notes the
  last round taken on the page, so a later run never acts on answers chat
  has since superseded.

## Dependencies

- **question-rounds** — the surface, the round rules, the page and its
  protocol.
- **council-gate** (`/architect`, `/product-design`) — the offer becomes a
  question in a round; the verdict is recorded as today.

## Open questions

- A Confirm draft over the 256 KiB a database document holds: the round
  then carries the summary only and the draft is shown in chat. Whether
  splitting it across documents is worth the complexity waits on a draft
  that size.
