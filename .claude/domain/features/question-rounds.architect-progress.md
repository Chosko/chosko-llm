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
- Round 1: q1–q11 published, awaiting answers. Wake: the page's Send button
  posts a comment to Claude; fallback reply `go`.

## Covered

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

## Open questions

- Database document size cap, to measure in the first slice.
