# Area handoff files

One file per area carries the area's state from one agent to the next.

## Path

`.claude/sessions/pending/<id>/agent-<area>.md`, for the whole conversation,
before and after any `/session-save`.

- `<id>` is the conversation id the orchestrator picked when the mode turned
  on (SKILL.md § SWITCHING THE MODE); the folder is git-ignored and belongs to
  this conversation alone.
- `<area>` is a short kebab-case name for the area, kept the same for the
  whole conversation.
- `/session-save` commits a snapshot copy of the folder's handoffs into
  `.claude/sessions/<stem>/`, `<stem>` being the new session file's name
  without `.md`; the pending files stay where they are and agents go on
  writing them.

## Contents

Written for a reader with no context:

- the files and functions (or named regions) the area owns;
- constants and their current values;
- rules the owner set;
- the rejected-by-owner list — always kept, never retried;
- the verification recipe that works;
- pitfalls.

## Rules

- **Current state only.** No history, no log of past tasks.
- **About 120 lines at most.**
- **Read first, rewrite at the end.** The agent reads it before anything else
  and rewrites it with a file write as the last act of every task. The write
  refreshes the file's modification time, which keeps the pending folder
  from being swept as stale.
- **Retiring agents.** An agent whose context has grown large — typically
  after two or three tasks — writes its handoff before it is dropped; the
  area's next task goes to a fresh agent.
- **Rebuild when missing or stale.** The next agent for the area rebuilds it
  from the code regions the area owns, then continues.

The orchestrator never reads a handoff's contents; it passes the path.
