# Orchestrate mode — is it on?

Authority for: the one check a feature makes to know whether orchestrate mode
is on in this conversation, and the `Orchestrate mode policy:` line that
turns it on by default.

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

A context summary of this conversation carries the state across compaction
as `orchestrator mode: on` or `orchestrator mode: off`, and the summary's
line wins over the `CLAUDE.md` line: `off` is what keeps a `--off` holding
for the rest of the conversation.

The line applies to top-level conversations only. A subagent — an area
agent, a conversation subagent such as `/task-add` or `/architect`, a
runbook step agent, a delegated `/task-implement` agent — is never in
orchestrate mode because of the line, whatever the `CLAUDE.md` it reads
says, and is in the mode only if its own conversation ran
`/orchestrate-mode`. A session another session starts as its own top-level
conversation, such as a cloud session, is not a subagent, and the line
applies to it.

## Not part of the policy

The mode is independent of the interaction policy (`./policy.md`): it changes
how work runs, never which gates wait. Under either policy a citing feature
applies `./gates.md` and `./messages.md` exactly as it would with the mode
off.
