# Orchestrate mode — is it on?

Authority for: the one check a feature makes to know whether orchestrate mode
is on in this conversation, the `Orchestrate mode policy:` line that turns it
on by default, the context-summary line that carries the mode and its pending
handoff folder across compaction, and the sweep of stale pending folders.

Read by every feature whose behaviour changes under orchestrate mode, at the
point that behaviour applies. What a citing feature does with the answer is
stated in that feature, never here.

---

## The check

In a top-level conversation, orchestrate mode is **on** when either holds:

- the project's `CLAUDE.md` carries the line `Orchestrate mode policy: on`
  and this conversation has not turned the mode off with
  `/orchestrate-mode --off`;
- this conversation turned it on with `/orchestrate-mode` and has not turned
  it off since.

Otherwise it is **off**. The value `off`, or no line, leaves the mode off
until `/orchestrate-mode` turns it on. A line with any other value stops the
feature with:
`CLAUDE.md's Orchestrate mode policy is "<value>" — it must be on or off.`

A context summary of this conversation carries the state across compaction,
and the summary's line wins over the `CLAUDE.md` line: `off` is what keeps a
`--off` holding for the rest of the conversation. The line is one of:

- `orchestrator mode: on — handoffs in .claude/sessions/pending/<id>/` — on.
  Any line that starts `orchestrator mode: on` reads as on. Its folder clause
  is where the conversation's id, and so its pending handoff folder, survives
  compaction: a feature that needs the folder takes it from this clause, or
  from the mode-on confirmation earlier in the conversation, and never by
  listing `.claude/sessions/pending/`.
- `orchestrator mode: off` — off.

The line applies to top-level conversations only. A subagent — an area
agent, a conversation subagent such as `/task-add` or `/architect`, a
runbook step agent, a delegated `/task-implement` agent — is never in
orchestrate mode because of the line, whatever the `CLAUDE.md` it reads
says, and is in the mode only if its own conversation ran
`/orchestrate-mode`. A session another session starts as its own top-level
conversation, such as a cloud session, is not a subagent, and the line
applies to it.

## The pending-folder sweep

Each orchestrated conversation keeps its live area handoffs in its own
git-ignored folder, `.claude/sessions/pending/<id>/`, whose modification time
— and that of the files in it — is its only sign of life. A feature that
sweeps runs this one command, `<own>` being the conversation's own pending
folder as `.claude/sessions/pending/<id>` with no trailing slash, or empty
when the conversation has none:

```bash
own=<own>; n=0
for d in .claude/sessions/pending/*/; do
  d=${d%/}; [ -d "$d" ] && [ "$d" != "$own" ] || continue
  find "$d" -mtime -15 | grep -q . || { rm -rf -- "$d"; n=$((n+1)); }
done; echo "$n"
```

It deletes every other folder holding nothing modified in the last 14 days.
Its only output is the count: when it is above zero, the feature reports one
line, `Swept <n> stale pending handoff folder(s).`, and otherwise says
nothing. No folder is listed, no file is read, nothing is asked.

## Not part of the policy

The mode is independent of the interaction policy (`./policy.md`): it changes
how work runs, never which gates wait. Under either policy a citing feature
applies `./gates.md` and `./messages.md` exactly as it would with the mode
off.
