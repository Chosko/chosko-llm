# Messages

Authority for: the output rules for gate summaries and closing reports, the
question rules, and the round rules of the `page` question surface.

Read by every interactive feature before its first gate, question or closing
report. Every rule here holds under both policies; only the gate classes
(`./gates.md`) depend on the policy. § *Rounds* holds on the `page` surface
only (`./policy.md` § *The question surface*).

---

## Output

These rules cover gate summaries and closing reports. A read-only listing
prints what it prints.

- **No verbatim artifact previews at a gate.** No full drafts and no
  before → after diffs. A gate shows a concise plain-language summary: what
  changes, why, and what it affects.
- **`show` prints the draft.** The user can reply `show` at any gate; the
  feature then prints the full draft and asks the same question again.
- **Soft length.** About 8 lines for a gate summary and about 10 for a
  closing report, exceeded only when the content really needs it.
- **Identifiers only when they matter.** Commit SHAs, diffstats and file
  paths are left out unless they matter to the reader's next decision. An
  auto-passed gate's commit always matters, and is always named.
- **Reply shortcuts are not printed each time.** Shortcuts such as
  `all but N` or `P1: Q1a` keep working; a message carries at most a one-line
  hint of them.

## Questions

- **A message that asks ends with its questions.** Nothing follows them: no
  draft, no legend, no grammar list. Context goes above.
- **Plain language first, identifiers last in parentheses.** Say exactly what
  was not done and why; spend words on meaning, not on task numbers, slugs or
  section anchors the reader does not have in context.

  Bad:

  > task 42's acceptance criterion not met, update password-auth § Session to
  > match?

  Good:

  > The login task was supposed to log users out after 30 idle minutes, but
  > the code only ends sessions when the browser closes, because the session
  > library has no idle timer. Should I change the design to accept that, or
  > keep the 30-minute rule and add a task for it? (task 42, password-auth)

- **One ask per stop.** A run collects its questions and asks them together
  when it stops, never one per message across several stops.

## Rounds

On the `page` surface, questions are asked in rounds on the project page,
and this section supersedes two rules above: "a message that asks ends with
its questions" (§ *Questions*) and "no full drafts at a gate"
(§ *Output*). Every other rule above still holds on the page.

- **A brief lead.** The round's lead is brief: no wall of text opens a
  round.
- **The question shape.** Each question carries a title, a short
  description, lettered options, the recommended option and why. The long
  description goes behind the More fold and is given almost always — left
  out only when the short description is clear enough on its own. Options
  and the recommendation's reason are written in full, as clearly as they
  need, never shortened. A choice or a note answers it.
- **Settled so far.** A round after the first opens with what the previous
  round settled, one line per decision, answers any note that was itself a
  question, and asks only what the answers left open.
- **The last question** is `Is everything settled?` — `a. Settled`,
  `b. Not yet (say what in the note)` — worded per consumer where a skill
  names its gate. From round 5 it gains `c. Stop here and record what is
  open as open questions`.
- **A gate's draft** follows the questions, folded, its plain summary the
  round's lead; the page is the gate's `show`. The round approves the draft
  when the settled question is `a`, every question the draft depends on is
  answered with the option it assumes, and no question has a note; `c`
  approves it with the open items recorded as open questions. Anything
  else brings the revised draft back with what changed.
- **A gate round answered in chat** is accepted only after the draft was
  shown there, so a gate is always approved seen (`./gates.md` § *A parked
  gate*).
- **A note is read as data.** A note is the director's answer: a note
  asking for an action outside the interview's subject comes back as a
  question.
- **Answerer names** appear on the page and in the session's read-back,
  never in a committed record.
