# Parked-step rounds

A runbook step parked under `unattended` asking its questions in rounds on
the project page when the surface resolves to `page`: the step's agent
writes questions with their context, the runner publishes them as a round on
the step's tab, the director answers and sends, and the step re-runs with
the answers — round after round until settled, approval gates included. The
pipeline dashboard moves onto the same page as progress tabs.

## Purpose

Under `unattended`, a step that asks a question parks, and its question is
printed in chat for an answer typed later. That fails four ways: questions
answered one at a time in the terminal; questions with no context answered
blind hours later; approval gates that can only be skipped, so every
unattended `/architect` step stalls; and every runbook's progress and
questions sharing one view. This feature answers all four on the engine
`question-rounds` provides.

## Scope and non-goals

In scope:

- The step agent's question block: the engine's round rules, the settled
  question and the draft with the surface `page`; `messages.md`'s question
  rules in chat.
- The runner, with the surface `page`: publishing each round to the
  interview `runbook-<runbook id>-step-<n>`, the chat pointer, unparking on
  a wake or `P<n> answered`, gate rounds, handing the approved draft to the
  re-run, closing the interview.
- The pre-ask and the closing report's follow-ups pointing to the tab.
- `pipeline-dashboard` on the project page: a progress tab per runbook and
  one for task runs, its data in the page's database, the pending question
  as a database document, adopting the existing dashboard artifact, and a
  parked step's row linking to its question tab.

Non-goals:

- **Tasks parked by `/task-implement`.** Their unpark is a transaction on a
  branch with its own rules; they stay in chat.
- **`/runbook-run --inline`**, where the session asks its own questions: it
  follows `question-rounds` as any interactive run does.
- **Input in a progress tab.** It shows progress and links to question
  tabs.
- **Step agents on the page.** Only the runner reads and writes it.

## Architecture

Built on markdown bodies per `technical-direction.md`, on `question-rounds`
and `unattended-parking`.

- **Subagent contract.** When the preamble says questions are answered on
  the page, the `QUESTIONS FOR USER` block follows the engine's round rules
  (`messages.md` § Rounds): it ends with the settled question, and a gate's
  block leads with the gate's plain summary and ends with the literal line
  `DRAFT` and the full draft. Otherwise it follows `messages.md`'s question
  rules as they stand for chat. On a re-run each `unparked with
  answer:` bullet answers one round, oldest first; until the latest
  settles, the agent asks the next round, only what is still open; once it
  settles, it works on. An approved draft handed to it is written as it
  stands. A class 3 gate is never put on the page.
- **Runner — parking.** On a block, the runner parks the step as today and
  publishes the block as the next round of the step's interview; the chat
  shows one pointer per step — what stopped, how many questions, which
  round, that the run goes on, and how to answer. A gate round is recorded
  as questions, not as an `approval gate` item, and is approved only seen:
  on the page, or in chat after the draft was shown. `parking.md`'s
  rejection rule and `gates.md` § A parked gate name this case.
- **Runner — unparking.** A wake for the step's interview or `P<n>
  answered` reads the latest round. Any open question leaves the step
  parked, named in one line. Otherwise the runner appends `unparked with
  answer: round <r>:` and one line per question, without answerer names, to
  `Context:`. A round that approved its draft opens `round <r>: approved
  the draft <hash>`, and the re-run's prompt carries that draft, read from
  the page; a draft that cannot be read or whose hash differs is not an
  error — the bullet says so, and the agent drafts again and asks again.
  `c` on the settled question approves as the engine says, and the step
  records the open items in its own output.
- **Runner — close.** At `[x]` the step's interview closes. A `[!]` step
  keeps it until `/runbook-clean` sweeps the runbook.
- **Dashboard.** The dashboard reads the engine's page protocol whenever it
  is on, whatever the surface, and owns its tabs: one per runbook
  (`progress-runbook-<id>`) and one for task runs (`progress-tasks`). Its
  generator writes a tab's data into the page's database instead of
  republishing a data file; its view is a file it adds to the artifact. The
  pending question waits as a database document its view shows as today's
  modal, for questions outside parked steps: attended relays and
  `/task-implement`. On first use it adopts the existing `Pipeline
  <folder>` artifact as the project page, and its user-scope state folder
  keeps only the per-user URL cache. A `[P]` row whose step has an open
  interview links to its question tab, and the "now" panel says a step
  waits on answers.

## Data and state

- **`Context:`** keeps the record: the parked question and every round's
  answers as dated bullets, with no names. The draft stays out of it: the
  page holds it until `[x]`, and the committed document is the record after.
- **The page** holds the step's rounds, answers and drafts, per
  `question-rounds`, and the dashboard's tab data.
- **The handle** `P<n>` is kept across a step's rounds.

## Interfaces and contracts

- **Preamble.** Under `unattended` with the surface `page`, the step's
  preamble adds that its questions are answered on the page, in rounds,
  which switches the contract's page rules on.
- **Cost.** Each round re-runs the step from the start; the round-5 stop
  bounds it.
- **Failure contract.** Per the engine: answers already given are read
  first, then the step's next ask goes out as today's chat block. The run
  never fails on the page, and the dashboard never fails on it either.

## Dependencies

- **question-rounds** — the rules, the page, both protocols.
- **unattended-parking** — parking, unparking, handles, pre-ask; amended so
  page rounds are its documented case.
- **pipeline-dashboard** — amended for the move onto the project page.
- **runbook-suite** — `Context:` bullets, the runner's loop, `/runbook-clean`.

## Open questions

- Bringing `/task-implement`'s parked tasks onto the page once this slice
  has run for real.
