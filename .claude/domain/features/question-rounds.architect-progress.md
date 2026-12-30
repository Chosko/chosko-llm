# /architect progress — question-rounds

Input: free-form (`Source: prompt`), from Chosko/chosko-llm#25 and the review
of cold-outreach's trial changes. Policy: attended. Questions answered on a
page, as a live test of the design.

## Where the questions are

- Page: https://claude.ai/artifact/WYPy5sDnTr4KqhRcrTXcgC (slug
  `ef3b3b5e-0ec1-4fb0-b642-7bc701c1cb7d`), title `Questions chosko-llm`,
  capabilities `db`, `comments`. Page source:
  the scratchpad prototype, to become the engine's page asset.
- Interview document: `interviews/architect-question-rounds`.
- Rounds: `interviews/architect-question-rounds/rounds/r<n>` —
  `{n, intro, settled[], noteAnswers[{q,text}], questions[{id,label,title,context,options[[k,t]],recommended,why}], draft?[{name,text}]}`.
- Answers (written by the page): `interviews/architect-question-rounds/answers/r<n>-q<k>` —
  `{round, q, choice, note, updatedAt}`.
- Round 1 (q1–q11): answered, all recommended options, settled. Send woke
  the session.
- Round 2 (q12–q16): Confirm gate, not settled; notes on Q12 and Q13.
- Round 3 (q17–q21): not settled; a note asked for a peer review before
  writing. A fresh agent reviewed the draft (12 findings, identity view).
- Round 4 (q22–q31): the review's fixes to accept or reject, the page
  identity, and the Confirm gate on the draft with every fix applied,
  awaiting answers. The latest draft is the round's `draft` field.

## Covered

- Shape, data, interfaces, seams and dependencies: drafted as the three
  documents in round 2.
- Shape proposed as questions: engine owner, pages per project, rounds in
  the database, draft storage, wake signal, settled-with-notes rule, round
  limit, document split, task-parking scope, answerer names.

## Decisions so far

- Accepted from the review: a `Question surface: chat | page` axis with
  `--page` / `--chat`, owned by interaction-engine; one owner for format,
  documents, protocol and page; generic round rules in `messages.md`; page
  signal with terminal fallback; three slices (engine + `/architect`, parked
  runbook steps, `/product-design`); the dashboard never fails a run;
  cold-outreach's review fixes carried along.
- Round 1: engine in interaction-engine; one question page per project;
  rounds in the database; drafts in the round's document; Send wakes the
  session; settled approves a draft only with no notes; round-5 stop
  option; three new documents then amends of interaction-policy,
  unattended-parking, pipeline-dashboard; task parking out of scope;
  answerer names recorded.
- Round 2: PHASE 0 asks stay in chat; interview documents deleted once the
  record is committed; one artifact per project carries question tabs and
  the dashboard's progress tabs (a tab per runbook); the artifact is named
  from the origin remote's owner/repo, not the folder.
- Round 3: one static page, every tab's data in the database; the engine
  owns the shell and questions view, the dashboard ships its own view;
  the dashboard moves in slice 2.

## Open questions

- None beyond those in the draft. Database cap: 256 KiB per document.
