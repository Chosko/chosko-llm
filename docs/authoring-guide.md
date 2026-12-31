# Authoring guide

This guide covers how to write new features of any kind — **commands**,
**skills**, **claude-md** artifacts, **statuslines**, and **hooks** — in this
repo so the `chosko-llm` CLI can install them.

## docs/ is authoring-time-only — never a runtime source

`scripts/cmd-add.sh` installs only `commands/`, `skills/`, `claude-md/`,
`statusline/`, and `hooks/` into `~/.claude/` (or, in local scope, into the
project's `.claude/`). `docs/` is never copied there, and a deployed
command/skill runs with the user's own project as its working directory, not
this repo — so a path like `docs/authoring-guide.md` does not exist at
runtime for an installed feature.

This document (and README.md, and a task's Hints when the task is about
improving this repo) may safely reference `docs/` paths, because those are
read by a human or by Claude Code working **on this repo**, at authoring
time. What must **never** happen: a `commands/*.md` or `skills/*/SKILL.md`
body instructing the agent executing that command/skill to read a `docs/`
path at runtime. Any procedural content a shipped command or skill actually
needs must be stated inline in that command/skill's own file — or, if it
needs to reach the user's global `CLAUDE.md`, shipped as a `claude-md`
feature, since that's the only `docs`-adjacent content that actually gets
merged into an installed target. See CLAUDE.md's "Authoritative references"
section for the one-line pointer back to this note.

## Frontmatter schema

Every feature file starts with a YAML frontmatter block. All four fields below
are required on every kind; hooks add `event:` (see the `replaces:` section for
that table). Three further keys are optional on every kind: `replaces:`, for a
feature that changes kind, `requires:`, for a feature that reads a file
inside another one, and `project-policy:`, for a feature that states the rule
for a per-project fact. Each has its own section below. For the two `.sh` kinds the
block lives in a bash no-op heredoc rather than at the top of the file — see the
statusline and hook sections.

This rule governs **shipped features** — the artifacts under `commands/`,
`skills/`, `claude-md/`, `statusline/` and `hooks/` that the CLI installs. A
repo-local skill under this repo's own `.claude/skills/` is not a feature and
carries no `version:` at all; see "Repo-local skills are not features" below.

```markdown
---
name: refactor-reviewer
version: 1.2.0
type: command            # or: skill | claude-md | statusline | hook
description: One short sentence summarizing the feature.
---

# Body of the command/skill in markdown follows...
```

| Field         | Rules                                                                    |
| ------------- | ------------------------------------------------------------------------ |
| `name`        | kebab-case. MUST match the filename (without `.md`) or the skill folder. |
| `version`     | Semantic version, e.g. `0.1.0`, `1.2.0`. Required — install will refuse without it. |
| `type`        | `command` for `commands/*.md`, `skill` for `skills/*/SKILL.md`, `claude-md` for `claude-md/*.md`, `statusline` for `statusline/*.sh`, `hook` for `hooks/*.sh`. |
| `description` | A single paragraph, no line breaks, saying **what the feature does and when to use it** — front-loaded and short. Budgets, the hard cap, and what does *not* belong here are in [§ The `description` contract](#the-description-contract) below; flags and contracts go in the body header ([§ The body header](#the-body-header)). `chosko-llm ls` does not print `description` at all (see its `NAME KIND INSTALLED LATEST STATUS REQUIRES` columns), so its length never affects that table. |

### <a id="the-description-contract"></a>The `description` contract — what + when, short

Claude Code injects every installed feature's `description` into the system
prompt at session start, as one `- name: description` line per feature, and
truncates each at 1,536 characters ("Put the key use case first: the combined
description and when_to_use text is truncated at 1,536 characters in the skill
listing"). A description is therefore a per-session cost paid by every user who
has the feature installed, whether or not they ever invoke it — and everything
past the cap is silently gone. Measured on this repo at v1.57.4: 38 features put
~45,100 chars of description on disk, the model received ~7,600 tokens of it
before the first prompt, and the seven longest lost their tails, which is where
the flags lived.

The contract every shipped `description` follows:

- **What, then when, front-loaded.** The first clause says what the feature
  does; the next says when to use it. The key use case comes first, because
  that is what the harness matches on and what survives a cut.
- **Manual features: ≤ 60 words / 400 chars.** A command or skill the user
  invokes by name.
- **Auto-trigger skills: ≤ 150 words / 1,000 chars.** The skills Claude selects
  on its own — `claude-council`, `runbook-suggest`, `pipeline-suggest`,
  `follow-ups-resolve`, `pipeline-dashboard`. Trigger phrases first; any "Not
  for" list last.
- **Hard fail above 1,536 chars.** The harness cuts there; a description that
  long has already lost whatever it put at the end.
- **Never ` --- ` inside a description.** The harness truncates the description
  at that token: `runbook-clean`'s once said "the surrounding `---` rules", and
  the model saw 145 of its 1,111 chars.
- **Pipeline stage: exactly one clause.** A feature that has a stage in the
  product pipeline names it once, in the shipped form — "stage 5 of the
  pipeline: turns a feature document into tasks; its output is
  `/task-implement`'s input" — and does not restate it.
- **Not here:** flags, argument grammar, refusal lists, read-only contracts,
  commit/push defaults, edge cases. They live in the body header, below.

Budgets are in characters and words, not tokens: the repo forbids a tokenizer
dependency, and characters are what the harness caps on anyway. `/context-budget`
(repo-local, see below) flags a description over 60 words (150 for the five
auto-trigger skills), over 1,536 chars, or containing ` --- `.

### <a id="the-body-header"></a>The body header — where the flags live

Every shipped body opens, right after the frontmatter, with a `#`-comment
header: a `# /name` line, a one-paragraph summary, `# Usage:` lines, and
`# Examples:`. `commands/task-list.md` is the shape:

```markdown
# /task-list
# Global command: print the project's task backlog as a compact summary,
# optionally filtered by status. Read-only — never modifies any file. …
# Usage: /task-list
#        /task-list <STATUS>
# Examples: /task-list
#           /task-list MISSING
```

That header is the **authority at run time for flags and contracts** — every
flag, mode, refusal, read-only guarantee and commit/push default the description
no longer carries. It costs nothing per session: a body is loaded only when the
feature is invoked. And a human loses nothing either: `chosko-llm show
<feature>` prints the header under the description in every view — the
contiguous lines starting with a single `#` immediately after the frontmatter,
stopping at the first blank or non-`#` line — so `show` stays useful without a
flag; `--content` still prints the full body instead.

Every shipped body has one. A reference library's (`task-engine`,
`pipeline-engine`) is a two-line "read by path by …; not invoked" note. The two
`.sh` kinds are the exception by construction: their heredoc terminator sits
between the frontmatter and the first comment, so `show` prints nothing extra for
them, which is what a body with no header does.

### Loading-control keys

Claude Code recognises three frontmatter keys that decide when a feature's
description and body are loaded. This repo may use them:

| Key | Effect | Kinds |
| --- | --- | --- |
| `disable-model-invocation: true` | The description is kept out of the model's context; only the user can invoke the feature, by typing `/<name>`. | commands, skills |
| `user-invocable: false` | Hidden from the `/` menu; only the model invokes it. | commands, skills |
| `paths:` | The skill loads only when files matching its globs are in play. | skills only — commands do not support it |

`disable-model-invocation: true` is the right key for a reference library nobody
invokes and for a wizard the user always starts by hand: the feature stays
listed and typeable, and its description stops costing every session.

`scripts/lib.sh`'s `parse_frontmatter` reads a fixed list of keys (`name`,
`version`, `type`, `description`, `replaces`, `requires`, `event`, `matcher`,
`project-policy`)
and quietly ignores every other key, so unknown keys — these three,
`allowed-tools`, anything Claude Code adds later — pass through `chosko-llm
add` / `update` untouched and are never a rejection path.

### `replaces:` — the optional fifth field

A fifth key, `replaces:`, is optional and unset on almost every feature. Set it
only when a feature **changes kind** — most often when `commands/<n>.md` is
rewritten as `skills/<n>/SKILL.md`.

Install is copy-based and never prunes, so without it the old artifact stays
installed forever next to the new one: two definitions of one `/<n>` slash
command. `update --all` would only report
`Skipping command '<n>': no source in managed clone.` and leave it there.

```markdown
---
name: context-build
version: 1.0.0
type: skill
description: Build a navigation context layer.
replaces: command:context-build
---
```

| Field      | Rules                                                                  |
| ---------- | ---------------------------------------------------------------------- |
| `replaces` | Optional. A kind-prefixed spec: `command:<name>`, `skill:<name>`, `claude-md:<name>`, `statusline:<name>`, or `hook:<name>`. Names the artifact this feature supersedes. A feature may not name itself. |
| `event`    | Required on `hook` features, ignored on every other kind. The Claude Code hook event the script wires into — `PreToolUse`, `SessionStart`, and so on. Install refuses a hook without it, since the wiring prompt cannot name an event it was not told. |
| `matcher`  | Optional, `hook` only. Narrows the event to one tool (e.g. `AskUserQuestion`). Omit it for events that take no matcher. |

What the CLI does with it:

- `chosko-llm add <spec>` / `chosko-llm update <spec>` — after installing the
  feature, if the named artifact is installed, remove it (same deletion
  semantics as `chosko-llm rm` for that kind) and log
  `Migrated command 'context-build' -> skill 'context-build'`. If it is not
  installed, nothing happens and nothing is logged.
- `chosko-llm update --all` — when an installed artifact has no source in the
  managed clone, the clone is scanned for a feature declaring `replaces:` for
  it. On a hit, the replacement is installed and the stale artifact removed. On
  no hit, the usual `Skipping … no source in managed clone.` warning is emitted.

Two lessons from the first real migration (`context-build` and `context-update`,
both `commands/<n>.md` → `skills/<n>/SKILL.md` in v0.46.0):

- **Delete the old file in the same commit that adds the new one.** `replaces:`
  cleans up the *user's* install; it does nothing about the clone. Leaving
  `commands/<n>.md` in the repo alongside `skills/<n>/SKILL.md` gives two
  sources for one name, and `resolve_feature` has to be disambiguated with a
  `command:` / `skill:` prefix on every call.
- **Version the new artifact above the old one.** `update --all` compares
  versions, so the replacement must be a bump on what the user has installed, or
  the migration path is never taken. Continue the old feature's version series
  rather than restarting at `0.1.0` — a command-to-skill rewrite is not a new
  feature to its users.

**Drop the key a release or two after the migration has propagated.** It exists
to fix up installs that predate the rename; once everyone has run
`chosko-llm upgrade && chosko-llm update --all`, it is dead weight, and a stale
`replaces:` will delete a genuinely new artifact if someone later reuses the old
name for the old kind.

### <a id="requires"></a>`requires:` — the optional dependency field

A feature body that reads a file inside another installed feature — the way the
`task-*` suite reads `skills/task-engine/references/*.md` — breaks the moment
that other feature is not installed, and the failure surfaces as an agent
following a dangling path mid-run rather than as anything the CLI said. Declare
the dependency instead:

```markdown
---
name: task-add
version: 2.0.0
type: command
description: Author a task into the project's backlog.
requires: skill:task-engine
---
```

| Field      | Rules                                                                  |
| ---------- | ---------------------------------------------------------------------- |
| `requires` | Optional, valid on every kind. A comma-separated list of kind-prefixed specs — `command:<name>`, `skill:<name>`, `claude-md:<name>`, `statusline:<name>`, `hook:<name>` — naming the features this one reads from. Whitespace around the commas, and around the kind colon, is tolerated. An entry with no kind prefix is refused at install time, naming the offending entry. |

Two or more, in one line:

```yaml
requires: skill:task-engine, command:task-add
```

What the CLI does with it:

- `chosko-llm add <spec>` — after the feature resolves and passes validation,
  but **before anything is copied**, each named feature that is not already
  installed is installed first, logged as
  `Requirement of command 'task-add': installing skill 'task-engine' first`.
  One already installed is skipped with a single info line. One that cannot be
  installed — absent from the managed clone, or wrong for the scope — aborts
  that feature having copied nothing for it; other names in the same call still
  run, and the exit code is 1. A requirement installs into the same scope as
  its dependent and obeys the same global-only / local-only rules.
- `chosko-llm add --all` — unchanged, and needs no change: it installs every
  feature in the clone, so every requirement is satisfied incidentally.
- `chosko-llm rm <spec>` — refuses when any installed feature declares this one
  in `requires:`, naming every dependent. `chosko-llm rm <spec> --force`
  removes it anyway and warns naming the dependents it just broke.
- `chosko-llm update` and `chosko-llm ls` ignore the key. `update` re-copies
  what is installed, and a requirement already installed is already in that
  set. The declaration itself is visible through `chosko-llm show <feature>
  --content`.

Three limits, all deliberate:

- **One level deep.** A requirement's own `requires:` is not followed.
- **Unversioned.** `requires: skill:task-engine` names a feature, never a
  version range. Keep a shared file backward-compatible instead.
- **Non-transitive, and not a graph.** There is no solver, no lockfile and no
  cycle detection — the moment a dependency needs one, it has outgrown this
  repo's rules.

**Write the path the dependent actually reads as a path relative to the
citing body**, never an absolute install home and never a `docs/` path.
`requires:` guarantees the file is installed; it does nothing about a body
that looked in the wrong place.

Count directories from the citing file up to the install home, then down. A
supporting file at a skill's root sits at the same depth as its `SKILL.md`
and takes the same form; only a file under `references/` is one level deeper.
The target need not be under `references/`.

| From | To | Form |
| --- | --- | --- |
| a file in a skill | another file in the same skill | `./<file>.md` — or `./references/<file>.md` from `SKILL.md` |
| a file at a skill's root | anything in another skill | `../<other>/…` |
| a file under a skill's `references/` | anything in another skill | `../../<other>/…` |
| a command | anything in a skill | `../skills/<other>/…` |

Never `${CLAUDE_HOME:-$HOME/.claude}/skills/<name>/…`, never `$HOME/.claude`,
never `~/.claude`. That form is broken, not merely unfashionable:
`chosko-llm add --local` repoints `CLAUDE_HOME` to `$PWD/.claude` for the
duration of the install (`scripts/lib.sh`), but the *executing agent* expands
`${CLAUDE_HOME:-$HOME/.claude}` itself at run time and always lands on the
global home. A `--local` install therefore reads a different copy of the file,
or none at all, and says nothing about it.

The relative form is scope-proof by construction rather than by luck.
`--local` repoints the whole home, and `cmd-add` installs a `requires:`
dependency into that same home, so citing body and cited file are always
siblings under one root — whichever root it is. No probing, no fallback, no
second path to keep in step. It also extends the `./<file>.md` idiom the
`task-implement` and `pipeline-revise` skills already use for their own
supporting files, rather than introducing a second convention.

The `CLAUDE_HOME` override is not being abandoned: it still governs where
`install.sh` and every `scripts/cmd-*.sh` verb **writes**. What changed is that
shipped *bodies* stopped trying to re-derive it at read time, which they were
never able to do correctly.

A feature you want *consulted* is named, not pathed — `/follow-ups`, the
`claude-council` skill — and so is any check of whether an optional feature is
installed at all; see [§ Asking whether a feature is
installed](#asking-whether-a-feature-is-installed).
`scripts/check-home-paths.sh` is the guard — see [§ The home-path
guard](#the-home-path-guard) below.

### <a id="project-policy"></a>`project-policy:` — the per-project facts a feature rules on

A feature that **states the rule** for a per-project fact — a `CLAUDE.md` line
and its values, a claude-md section it needs, a git operation a `## VCS`
mapping must translate — declares it, so the setup commands can be checked
against it. Only the feature holding the rule declares; a feature that merely
consumes the fact does not. The value is a comma-separated list of specs, each
`<kind>:<value>`:

| Spec | Declares | Example |
| --- | --- | --- |
| `line:<marker>=<v1>\|<v2>\|…` | a `CLAUDE.md` line, the marker text without its trailing colon, and its allowed values — none after the `=` for a free-form value such as a path list | `line:Interaction policy=attended\|unattended`, `line:Parallel-safe files for /task-implement=` |
| `section:<claude-md feature>` | a claude-md section the feature reads or requires | `section:editing-discipline` |
| `vcs:<op>` | a git operation the feature's own body runs, which a `## VCS` mapping must translate | `vcs:mv` |

`git push` and `git pull` are not declared: the `## VCS` template handles them
in prose, not rows. No CLI verb acts on the key — `parse_frontmatter` returns
it for `scripts/check-setup.sh` alone, and a feature carrying it installs
exactly as before. The guard is [§ The setup guard](#the-setup-guard).

## <a id="commands"></a>Authoring a command

1. Create `commands/<name>.md`.
2. Add the frontmatter block above with `type: command`.
3. Write the command body in markdown — instructions to Claude Code when the
   user invokes `/<name>`.
4. Verify the file is discoverable: from a clone where `install.sh` has been
   run, `./bin/chosko-llm ls --available` should show
   `<name>  command  <installed-or-—>  <version>`.

The filename **must** match the `name` frontmatter field. `chosko-llm ls`
matches by `name`, but `chosko-llm add <name>` resolves files by filename, so
a mismatch will break `update --all`.

## <a id="skills"></a>Authoring a skill

1. Create `skills/<name>/`.
2. Inside it, create `SKILL.md` with the frontmatter block above and
   `type: skill`.
3. Add any supporting files alongside `SKILL.md` — they will be copied
   recursively when the skill is installed.
4. The folder name **must** match the `name` frontmatter field.

A skill does not have to be something the user invokes. Because a skill folder
is the only feature kind that can ship more than one file, it is also the way
to publish a **reference library** — files other features read by path while
they run, reached through `requires:` (see "`requires:` — the optional
dependency field" above) rather than through a slash command. `skills/task-engine/` is the example: its `references/*.md` files hold
the rules the `task-*` suite shares, its `SKILL.md` is a map of which file owns
which rule rather than a rule holder itself, and it takes no arguments, runs
nothing and produces no output.

Say so in the `description`, in one clause and in the words the harness reads
— the description is what skill selection matches on, so a library that does
not announce itself as one gets suggested to users who have no use for it —
and set `disable-model-invocation: true` so the description leaves the model's
context altogether (§ Loading-control keys). Repeat the statement in the body's
`#` header, for the agent that opens the file without having read the
frontmatter: a library's header is the two-line "read by path by …; not
invoked" note.

## <a id="statusline"></a>Authoring a statusline

1. Create `statusline/<name>.sh`, a directly executable/sourceable bash
   script — it must remain valid as the actual `statusLine` command Claude
   Code shells out to.
2. Because a `.sh` file can't start with a YAML block the way a `.md` file
   can, the frontmatter lives inside a bash no-op heredoc placed right
   after the shebang:

   ```sh
   #!/usr/bin/env bash
   : <<'CHOSKO_FRONTMATTER'
   ---
   name: session-statusline
   version: 0.1.0
   type: statusline
   description: One short sentence summarizing the feature.
   ---
   CHOSKO_FRONTMATTER
   # ... the actual status line script ...
   ```

   `parse_frontmatter` in `lib.sh` just scans for the first `---`/`---`
   pair regardless of where it sits in the file, so this reads identically
   to a `.md` frontmatter block while the shipped script stays a no-op to
   execute — `: <<'...'` is a bash null command reading (and discarding) a
   heredoc.
3. The folder name (minus `.sh`) **must** match the `name` frontmatter
   field, same rule as commands and skills.
4. `chosko-llm add <name>` installs the script to
   `$CLAUDE_HOME/statusline/<name>.sh` and then prints a copy-pasteable
   prompt for a Claude Code session to merge the top-level `"statusLine"`
   key into `$CLAUDE_HOME/settings.json` — this repo intentionally does not
   edit `settings.json` itself (arbitrary JSON shape this repo doesn't own,
   and the project avoids adding a `jq`/`python` dependency for shell-side
   brace-matching).

## <a id="hook"></a>Authoring a hook

1. Create `hooks/<name>.sh`, an executable bash script Claude Code runs on a
   hook event. Frontmatter goes in the same bash no-op heredoc a statusline
   uses, plus the two hook-only keys:

   ```sh
   #!/usr/bin/env bash
   : <<'CHOSKO_FRONTMATTER'
   ---
   name: remote-session-protocol
   version: 0.1.0
   type: hook
   description: One short sentence summarizing the feature.
   event: PreToolUse
   matcher: AskUserQuestion
   ---
   CHOSKO_FRONTMATTER
   # ... the actual hook script ...
   ```

2. The filename (minus `.sh`) **must** match the `name` field, same rule as
   every other kind.
3. **Never use `set -euo pipefail` in a hook.** This is the one place the
   repo-wide rule is inverted: a `PreToolUse` hook that exits 2 *blocks* the
   tool call, so an incidental failure under `set -e` turns into a block the
   author never intended. End every path in an explicit `exit 0` and let the
   script's stdout carry the decision instead.
4. A hook that declines to decide prints **nothing** and exits 0 — that is how
   the gated branch stays a no-op rather than interfering.
5. `chosko-llm add <name> --local` copies the script to
   `$CLAUDE_HOME/hooks/<name>.sh` and prints a copy-pasteable prompt for a
   Claude Code session to merge it into the project's `settings.json`. As with
   the statusline, this repo does not edit `settings.json` itself. The wiring
   prompt names `$CLAUDE_PROJECT_DIR/.claude/hooks/<name>.sh`, never an
   absolute path — `settings.json` is committed and travels to other machines
   and to cloud containers.

**Hooks are local-only**, the mirror of the statusline's global-only rule: a
hook only fires where it is committed, and a cloud container clones the
repository and nothing else, so a hook wired into a global `settings.json`
could never reach the agent it governs. `add`/`rm`/`update` on a single hook
fail without `--local`; `--all` in global scope skips the hook pass; `ls
--global` omits hooks; `show --global` reports them as local-only.

Both halves must be committed — the script *and* the `settings.json` wiring —
and Claude Code snapshots hook config at session start, so a newly wired hook
needs a fresh session before it fires.

**Changing `event:` or `matcher:` in a released hook moves its wiring.** The
script is versioned; `settings.json` is not. `chosko-llm update` compares the
installed copy's frontmatter against the new source, and when either key moved
it warns, names the old slot to delete, and re-prints the wiring prompt. A
body-only change stays silent. Treat such a move as at least a **minor** bump,
and expect every user of the hook to edit their `settings.json` — the update
cannot do it for them.

## Global rules ship as `claude-md` — cite them, never restate them

Every shipped body is edited under `claude-md/editing-discipline.md`, whose
rule 4 — one rule, one place; everywhere else cites it by path — is what this
section applies to the three rules that are global by construction:

- **Tool discipline** is `claude-md:tool-usage-policy`, merged into the user's
  global `CLAUDE.md` and in force in every session. No `TOOL DISCIPLINE` block
  in a command or skill. Installing it is the recommended baseline for every
  feature in this repo.
- **Question delivery in a cloud session** is `hook:remote-session-protocol`.
  Write approval gates as "ask the user" or "stop for approval" and never call
  `AskUserQuestion` by name; the hook decides the delivery per session, and a
  body that hardcodes either one defeats it.
- **Commit message shape** is `claude-md:git-commit-style`. A feature body
  never teaches what a message looks like. It may still specify its own
  prescribed message form — the `Task <N>: …`, `Add task <N>: …` and
  `task-clean: archive tasks …` templates in
  `skills/task-engine/references/commit.md` — and commit hygiene (staging by
  explicit path, one commit per unit of work, the pull → re-sync → push
  protocol) stays in that file too.

What does belong in a body is a constraint specific to **that** feature —
"this is the only phase that shells out", "never use the Write tool on an
existing body file" — placed in the section it governs, not in a standalone
block at the top.

## Keeping the two `council-gate.md` copies in step

The optional claude-council decision gate is encoded twice, as
`skills/architect/council-gate.md` and
`skills/product-design/council-gate.md`. **Touch one, touch the other.**

This duplication is forced by the install model, not an oversight — do not
"fix" it by extracting a shared file. Skills install as self-contained
folders: `cmd-add` copies `skills/<name>/` recursively into `$CLAUDE_HOME`,
and nothing outside that folder travels with it. A shared file at, say,
`skills/_shared/council-gate.md` would exist in this repo and be absent on
every machine that installed the skill — the worst possible failure, because
it works for the author and breaks for everyone else. Two folders, two
copies, one obligation to keep them aligned.

**That rule is now conditional, and the condition is `requires:`.** A shared
file outside the reading feature's own folder is safe when it lives in a
skill of its own and every dependent declares that skill in `requires:`,
because `cmd-add` then installs the dependency with the dependent and
`cmd-rm` refuses to take it away. `skills/task-engine/` is the worked
example: `references/resolution.md` and its six siblings are read by
`/task-add`, `/task-list`, `/task-clean`, `/task-implement` and
`/task-review`, none of which carries a copy, and all five declare
`requires: skill:task-engine`. A shared
file parked in a folder nobody declares — `skills/_shared/` — is still the
broken version, because nothing installs it.

The council gate does not qualify, and the reason is the whole distinction.
`requires:` expresses **mandatory** dependencies only: it makes a feature
impossible to install without the thing it reads. The gate's contract is the
opposite — it must keep working when `claude-council` is **absent**, no-oping
quietly on machines that never installed it. That is an optional dependency,
which `requires:` cannot express, so the gate file has to travel inside the
folder that reads it. Two folders, two copies, one obligation.

Now that `skills/claude-council/` exists in this repo, a second version of the
same bad idea is available: parking the one shared copy *there*, next to the
skill the gate talks about. It fails identically and for the same reason. A
user who runs `chosko-llm add skill:architect` without
`chosko-llm add skill:claude-council` gets `architect/` and nothing else —
the reference dangles, and it dangles precisely on the machines where the gate
is supposed to no-op quietly. The gate must keep working when claude-council is
absent, which means the gate file has to travel inside the folder that reads
it. Still two copies, still two folders, still one obligation.

Each copy carries a header naming its sibling, so an editor who opens one
learns about the other immediately.

The two files are intentionally *near*-identical, not identical. The
divergences are flagged inline in both, and there are exactly two:

1. **Fold-back target.** `/architect` folds surviving minority dissent into
   the feature document's Open questions section; `/product-design` folds it
   into `product-design.md`'s design decisions (or
   `technical-direction.md`'s open-decisions section when the axis is
   recorded as explicitly open).
2. **The PHASE 3 write barrier.** `/architect` forbids writing any file
   before PHASE 3, so its copy documents the narrow carve-out that lets
   claude-council write its own report and transcript.
   `/product-design` has no such prohibition — it stubs documents in PHASE 1
   and writes in PHASE 3, 5, and 7 — so its copy says explicitly that no
   carve-out is needed.

A third difference is structural rather than textual: `/product-design`'s
copy is gated to PHASE 6's greenfield branch, since brownfield is
confirm-and-record over a stack that already exists and has no fork to
pressure-test.

Anything else that drifts between the two is a bug.

## Vendored skills

`skills/claude-council/` is not repo-authored. It is a copy of the upstream
project [TorpedoD/claude-council](https://github.com/TorpedoD/claude-council),
imported so the council gate is reachable through `chosko-llm add
skill:claude-council` instead of a second package manager. Treat it as
foreign code that happens to live here: don't refactor it to local taste,
don't restyle its prose, and don't split it up.

The copy is not verbatim. Three adaptations were applied at import and must be
re-applied on every re-sync (the third — the `# /claude-council` header block
that opens the body, per § The body header — is the same one every shipped body
carries):

1. **Frontmatter is pinned.** Upstream's `description:` is a `|` block scalar
   and it carries no `version:` or `type:` — `parse_frontmatter` would read
   `description=|` and `cmd-add` would reject the file. The shipped block is a
   single-quoted one-line `description:` plus the required `name`, `version`,
   `type`. Keep it free of apostrophes: a YAML single-quoted scalar escapes
   `'` as `''`, and the naive quote-strip leaves that visible.
2. **No `~/.claude` literals.** Upstream hardcodes the install path in its
   SKILL.md; the shipped copy rewrites every one of them to the file-relative
   form above — `./scripts/…` and `./journal/…`, resolved against the skill's
   own directory — matching the citation rule in § `requires:`. Its
   install-path note says so, because those paths appear in `bash` lines that
   run from the project root and so have to be resolved against the skill's
   directory before they are run. The two `council-gate.md` copies do not name
   a path to this skill at all — they ask for it by name, per § Asking whether
   a feature is installed.

Upstream drift is resolved by a manual re-sync — re-fetch the tree, diff it
against `skills/claude-council/`, re-apply those two adaptations, bump the
skill's `version:` and the root `VERSION`. There is no submodule, no lockfile,
and no automatic update path, by the same reasoning that makes installs copies
rather than symlinks.

A vendored skill's runtime prerequisites are documented, not engineered away.
claude-council needs `jq`; the repo's "no new dependencies" rule governs this
repo's own `scripts/`, so the requirement is stated in the skill's text and in
the README instead of being rewritten in awk.

## Repo-local skills are not features

A vendored skill is foreign code that ships. A **repo-local** skill is the
opposite: repo-authored code that does not ship. It lives under this repo's own
`.claude/skills/<name>/SKILL.md` — the directory Claude Code reads project-level
skills from — and it is tooling for building the product, not part of it.
`.claude/skills/context-budget/` and `.claude/skills/rule-overlap/` are the two
that exist; see
[`.claude/domain/features/repo-local-audits.md`](../.claude/domain/features/repo-local-audits.md)
for why.

What that means concretely:

- **No `version:`.** The field exists for `cmd-add` and `cmd-update`, which will
  never see these files. `name`, `type` and `description` stay, because Claude
  Code needs them. The frontmatter-schema rule above does not apply here.
- **Invisible to every CLI verb.** `cmd-ls --available` walks
  `$CHOSKO_LLM_HOME/skills/`, not a project's `.claude/`, so `ls`, `add`,
  `update` and `rm` cannot see, install or remove one. There is nothing to
  exclude and no CLI change was needed to keep them apart.
- **Never installed.** They are invocable as `/<name>` while working in this
  repo, and nowhere else.
- **Root `VERSION` is not bumped** for a change confined to them — see
  § Versioning below.
- **Names must not collide with any shipped feature name.** Both are visible in
  a session in this repo, so a repo-local skill sharing a name with a shipped
  one would be ambiguous. Check the shipped catalogue before naming a new one.
- **`/context-budget` is where the `description` contract gets checked.** It
  flags a description over 60 words (150 for the five auto-trigger skills),
  over the 1,536-char hard cap, or containing ` --- ` — an observation, not a
  gate; see § The `description` contract for the rule it measures against.

One interaction is worth recording so a later reader does not file it as a bug:
`select_export_files` in `scripts/cmd-export.sh` selects `.claude/**/*.md`
(pruning only `projects/`, `history/`, `todos/`, `tasks/` and `TASKS.md`), so
`chosko-llm export` **does** carry these skills along. That is deliberate and
not a gap in the exclusion above: an export packages a repo's Claude config, and
repo-local tooling is part of that config. `ls --available` is the contract that
matters — an exported bundle is not an install.

## State that outlives a session belongs in a project document

A skill whose phases span multiple sessions must keep its state in a
versioned document inside the project, not in conversation history and not
behind a `--resume` flag. Conversation is gone next session; a flag is not
remembered weeks later.

`skills/product-design/` is the pattern: `.claude/domain/design-process.md`
records the method, the phase list, and a current-stage marker, and every
phase transition rewrites that marker **before** the phase ends. A later run
detects the document, reads the stage, summarizes where the last session
stopped, and offers to resume or start fresh — with no argument to pass.

Three rules make it work:

- **The marker is load-bearing.** A phase that ends without rewriting it
  degrades every later resume, and does so silently: the documents look
  finished while the marker points at the wrong place. Say so explicitly in
  the skill.
- **The marker is the state, not the documents.** A resume reads the marker
  to decide where to pick up, and reports a mismatch with the documents
  rather than re-deriving the stage from their contents.
- **The state document shrinks at the end of a round; it never grows.** It
  is scaffolding for work in flight, not a record of the project — the
  outputs are the record, and git history holds whatever text was cut. So
  every round that touches it ends by **deleting**: the first completion and
  each later amendment alike. Only durable rationale that would otherwise be
  lost survives, one terse line each, in a flat undated list; a superseded
  entry is deleted outright when its replacement lands, not tagged and kept.
  No dated revision sub-headers, no `[SUPERSEDED — see …]` blocks retaining
  verbatim text, no closing-record essay, and no stage marker grown into a
  changelog. Left unstated, sessions invent an append-only convention ad hoc
  and the file balloons — which is exactly what `design-process.md` did
  before this rule existed.

A skill that offers resume/start-fresh on an unfinished run should also
offer an **amend** path once its state document says the process is
complete: a targeted edit to the output documents that re-runs no phases,
moves no marker, and applies the same end-of-round deletion before it ends.
Without it, post-completion changes have no defined shape and accumulate in
the state document.

`/session-save` recognizes **exactly this class of document**. Its
known-artifact table maps the skill in flight to a resume artifact, and a row
qualifies only when that artifact is a project-scoped state document carrying a
resume marker — which is what this section defines. A skill that follows the
rule above therefore gets a pointer-form session file deferring to its own
state document; one that doesn't gets the full nine-section handoff instead. A
static instruction file shipped inside the installed skill folder is not a
resume artifact — it holds no state, and its path is relative to the skill
folder rather than to the project — so it never earns a row.

The runbook store is another instance of the same rule, for work rather than
for a skill's phases. `.claude/runbooks/<id>-<name>.md` (the path its index
block's `File:` line holds) holds an ordered list of
self-contained prompts and the `Done:` line each one earns when it runs, and
`.claude/RUNBOOKS.md` indexes them — both committed, both project-scoped,
neither reachable from conversation history or a `--resume` flag. The split is
the one this section asks for: **the body is the source of truth** and the
index is derived, holding nothing that re-reading the body could not rebuild,
which is why a hand-edited body reconciles itself at the next step rather than
needing a mechanism. See `.claude/domain/features/runbook-suite.md`.

## A question the user picks an answer from needs parallel arms

When a skill asks the user to choose, the answer is often rendered as
selectable options, and the labels are derived by re-voicing the question in
the user's mouth. Re-voicing happens **per arm**. So a disjunction whose arms
have different grammatical subjects yields labels that disagree about who
"I" is.

`skills/product-roadmap/` is the worked example, having shipped the bug
first. PHASE 0 asked:

> Do you already have an ordering in mind, or should I propose one?

Unambiguous as prose — the agent is speaking throughout. Rendered as options
it produced `I have an ordering` (I = the user, from arm one) beside
`I'll propose one` (I = the agent, echoing arm two): one pronoun naming two
people in one list. The option descriptions flipped with them, "*You* draft
an ordering" against "*You* tell me the sequence…".

Three rules, cheapest first:

- **Prefer no disjunction at all.** A single arm cannot disagree with itself.
  "Do you have an ordering in mind? If not, I'll propose one." puts the
  question in the first sentence and the default in the second — and the
  second is a *statement*, not an arm, so it never becomes a label.
- **Where both paths must be on screen, make the arms parallel** — same
  subject, same form — so re-voicing transforms both or neither. Possessive
  noun phrases do this well: "start from your ordering, or from my draft?"
  flips as a pair into "my ordering" / "your draft", and a collision becomes
  structurally impossible rather than merely unlikely.
- **Pin the reply mapping in the skill body.** Wording governs what an agent
  is *likely* to render; only a stated mapping governs what it *must*. One
  line — yes → `given`, no → `propose` — removes the last thing being
  re-derived on every run.

The test to apply before shipping any such question: *can one arm be re-voiced
without the other changing the same way?* If it can, the labels will
eventually disagree.

## Versioning

Use semver. Bump rules:

| Change                                                            | Bump  |
| ----------------------------------------------------------------- | ----- |
| Wording, typos, clarifications that don't change behavior         | patch |
| New capability inside the same task / additional optional inputs  | minor |
| Behavior change, removed capability, renamed flags, breaking I/O  | major |
| Project documentation only — see the exemption below              | none  |

Always bump after a meaningful edit. `ls` displays the installed and latest
versions side by side, so a forgotten bump leaves both columns showing the
same value and users have no signal that there is anything to refresh.

**Project documentation does not bump root `VERSION`.** A change confined to
`README.md`, `docs/`, `.claude/domain/`, `.claude/context/` or `CLAUDE.md`
itself bumps nothing and gets no changelog entry: no shipped artifact behaves
differently, so a user who upgrades receives an identical `~/.claude/` and a
version number that moved for nothing. The version stamp is a signal about
shipped behaviour, and spending it on internal prose is what makes it stop
meaning anything.

The boundary is the artifact, not the file extension. **A shipped feature's own
body — `commands/*.md`, `skills/*/SKILL.md`, `claude-md/*.md`,
`statusline/*.sh`, `hooks/*.sh` — is not documentation.** It is the product,
installed verbatim into `~/.claude/`, and a reworded instruction in it changes
what an agent does. It bumps both axes exactly as before, however prose-like
the edit looks.

**One exception, narrow: skills under this repo's own `.claude/skills/`.** They
are repo-local development tooling — no `version:` frontmatter, invisible to
every CLI verb, installed nowhere — so a change confined to them does not bump
root `VERSION`, for the same reason CLAUDE.md § Versioning gives: bumping for a
file no user receives corrupts the meaning of the version `install.sh` reports.
The rest of `.claude/` — context layer, domain layer, backlog — is unaffected
and bumps as usual. See "Repo-local skills are not features" above.

### The changelog rule

**A root `VERSION` bump without a matching `CHANGELOG.md` section is an
incomplete change.** Writing the entry is part of what the bump *is*, not a
courtesy someone remembers afterwards.

The rule's converse holds too, and is stated generically: **a change that does
not bump `VERSION` gets no `CHANGELOG` entry.** Anything exempt from the bump —
project documentation, and the repo-local skills under `.claude/skills/`, both
described above — therefore never appears in the changelog either. This follows
from the general rule rather than being a named exception, so it covers any
future exempt artifact on the same footing.

The per-feature `version:` field in a command's or skill's frontmatter is not
covered by any of this. `CHANGELOG.md` records root `VERSION` only; a feature
version has its own visible surface in `chosko-llm ls`.

#### Section schema

`CHANGELOG.md` lives at the repo root, beside `VERSION` and `README.md`. Its
preamble is a single line naming what the file is and pointing here for the
rules — the record never restates them; then one section per version:

```
## <version> — <YYYY-MM-DD>

- **<Subject>** <terse user-facing clause>
- **<Subject>** <terse user-facing clause>
```

- The date is the commit date of the commit that set that `VERSION` value.
- **One line per bullet.** A bullet is a bold `**Subject**` followed by a short
  clause — no colon after the Subject, no second sentence, no prose paragraph,
  no sub-bullet, no commit sha. This is a "what's new" notice someone reads
  while upgrading, not a design document; the reasoning belongs in the feature
  body, the domain layer or the commit that made the change.
- **The Subject names something the user recognises** — a CLI subcommand
  (`chosko-llm ls`), a slash command (`/task-implement`), a skill, a script, or
  a feature kind. Never an internal file, a `.claude/domain/*` or
  `.claude/context/*` path, or a helper function's name.
- The `**` markers are not decoration: `_render_changelog_sections` in
  `scripts/lib.sh` renders the Subject bold in a colour terminal and strips the
  asterisks when colour is off, so a bullet that starts with anything else
  reads as an undifferentiated run of text in `chosko-llm upgrade`.
- **Compress the boring ones.** Several small or uninteresting changes to
  shipped features become a single bullet naming only the shipped features it
  touched — never an internal dev doc or a navigation-layer file.
- **No `Added` / `Changed` / `Fixed` sub-headings.** With a hundred sections of
  two-to-five bullets, sub-headings would roughly triple the file's length and
  force a taxonomy judgement on every bullet, for a signal the bullet already
  carries by naming its artifact.

A section is written only when `VERSION` moves, so the documentation exemption
above means a section never records a documentation catch-up. Historical
sections that predate the exemption keep their recorded version — the values
`install.sh` reported are history and are not rewritten — and carry one neutral
bullet saying the release changed nothing user-facing.

#### Ordering: descending semver, not chronological

Sections are ordered newest version first by **semver**, never by date, and no
version appears twice.

This is forced by the repo's history, which is a DAG rather than a line:
commit `13e01c3` set `VERSION` to `0.53.0` on master while a side branch
independently ran `0.53.0` … `0.58.2`, the two merging at `bd2a1cf`, so
master's first-parent sequence jumps `0.53.0` → `0.59.0`. Chronological order
would interleave the two lines and make "everything above the version you had"
the wrong answer. Descending semver makes it exactly right, and coincides with
chronology everywhere outside that merge.

Every distinct `VERSION` value ever recorded gets a section, **branch-only
values included** — `chosko-llm channel <branch>` exists precisely so a clone
can sit on unmerged work, so a clone can genuinely be at a version master
never had.

#### Parser contract

Only three things about the file are load-bearing:

- `^## ` introduces a section.
- The **first whitespace-delimited token after `## `** is the version. That
  token is the only thing any parser reads.
- Everything until the next `^## ` is that section's body; everything above
  the first `## ` is preamble and is never printed.

Everything else on the header line — the separator, the date, the surrounding
whitespace — is presentational and may be reformatted without breaking
anything.

#### The guard

Nothing forces a `VERSION` bump to bring its section with it, so run the guard
whenever you bump `VERSION`:

```sh
./scripts/check-changelog.sh
```

It takes no arguments, reads only `VERSION` and `CHANGELOG.md`, writes nothing,
and exits 0 **in silence** when the file is in order. Otherwise it exits
non-zero naming the first invariant it found violated:

1. `CHANGELOG.md` exists and has at least one section.
2. The **top** section's version token equals the trimmed contents of
   `VERSION`. This is the one that catches the actual mistake; the other three
   are structural checks that keep the file parseable.
3. Version headers are strictly descending semver, with no duplicates.
4. The top section has at least one bullet — a bump that forgot its content
   rather than one that had none.

It proves nothing about whether the bullets are *true*, or whether they cover
everything the bump changed. It turns a silent omission into a caught failure,
which is the whole ambition.

It is deliberately **not** a consumer-side check. A warning from `install.sh`
or `chosko-llm upgrade` fires on the user's machine, long after the bump, at
someone who cannot fix it. The guard belongs where the mistake happens, in the
working repo — so it is not a subcommand either: `bin/chosko-llm` dispatches
only its known subcommand list, and `chosko-llm check-changelog` is an unknown
subcommand.

## <a id="the-routing-guard"></a>The routing guard

`check-changelog.sh` has three sibling authoring-time guards. The first is
`scripts/check-routing.sh`. It keeps the pipeline routing table,
`skills/pipeline-engine/references/routing.md` (the ownership authority the
pipeline's revision features read), honest about existence. Run it whenever
you add, rename, remove or re-kind a pipeline feature, add or drop a
`requires: skill:pipeline-engine` declaration, or edit the table:

```sh
./scripts/check-routing.sh
```

It takes no arguments, reads only `routing.md` and the frontmatter of
`commands/*.md` and `skills/*/SKILL.md`, writes nothing, and exits 0 **in
silence** when the table is in order. Otherwise it exits non-zero naming the
invariant it found violated:

1. Every row names a feature that exists in this repo, as a command
   (`commands/<name>.md`) or as a skill (`skills/<name>/SKILL.md`). A missing
   table, or a table with no rows, fails here too. A row is a line beginning
   `` | ` ``, and its name is the text inside the first pair of backquotes
   with one leading `/` stripped. `probes.md`'s `installed` probe reads rows by
   the same shape, so a formatting change to the table is a change to both.
2. Every shipped feature that declares `requires: skill:pipeline-engine` has a
   row.

It proves existence and nothing more. Whether a row's cells are *true*, and
whether a pipeline feature that doesn't read the engine has a row at all, are
questions of meaning and stay a reviewer's job. Like `check-changelog.sh` it is
repo-local: not a feature, no frontmatter, not a subcommand, installed nowhere.

## <a id="the-home-path-guard"></a>The home-path guard

The second sibling guard is `scripts/check-home-paths.sh`. It keeps the
citation rule in § [`requires:`](#requires) honest: a shipped body names
another shipped file by a path relative to itself, never by an absolute
install home. Run it whenever you edit a body under `commands/` or `skills/`:

```sh
./scripts/check-home-paths.sh
```

It takes no arguments, reads only the files under `commands/` and `skills/`,
writes nothing, and exits 0 **in silence** when every body is clean.
Otherwise it exits non-zero after naming each offending file and line, plus
the four relative forms to use instead.

Its parser contract is one line: an offence is one of the three home literals
— `${CLAUDE_HOME:-$HOME/.claude}`, `$HOME/.claude`, `~/.claude` — followed by
a `/skills/` or `/commands/` path segment, i.e. the literal used as the root
of a path to another shipped file. Both the single-line form and the two-line
wrap are matched, and there is no exemption. A bare literal with nothing joined onto it is prose (or a shell
assignment) and is not matched either way, which is what lets the install-path
notes and this guide explain *why* the form is wrong without tripping it.

### <a id="asking-whether-a-feature-is-installed"></a>Asking whether a feature is installed: name it

Citing a file and asking **whether a feature is available at all** are
different questions, and the second has no path answer.

A `requires:` dependency installs under the same home as its dependent, so a
relative citation is correct by construction. An **optional** dependency —
one `requires:` cannot express, because the feature has to keep working
without it — carries no such guarantee: it may sit in the user scope while
its reader was added with `--local`, or the reverse. Name it instead:

> Is the **`claude-council` skill** available in this session?

Claude Code resolves a command or skill by name across every scope it loads
from. A path cannot: relative finds the feature only in the reader's own
home, absolute picks one scope and misses the other. Both fail silently,
since an optional dependency's gate says nothing when the feature is absent.

The two `council-gate.md` copies work this way, as does `/follow-ups` —
`/task-implement`'s delegated agents are handed that command's name, never a
path. There are no exemptions in the guard: a body that seems to need an
absolute home is asking the installed question, and the answer is a name.

A home is derived in two places, neither of them a citation:

- the probe in `skills/pipeline-engine/references/probes.md`, a shell snippet
  that checks both scopes; its own file carries the rule;
- a body that writes or wires **state living in the user scope by design**
  resolves it, `${CLAUDE_HOME:-$HOME/.claude}`, with nothing joined onto it
  but that state's own path: `/session-statusline` locating the statusline
  script and the user `settings.json` (the statusline kind is global-only, so
  no `--local` copy exists for a relative path to find), and
  `pipeline-dashboard`'s per-project state folder and the project page's URL
  cache in `interaction-engine`'s `references/page.md` (both kept out of
  every working tree, whichever scope the skill is installed in). Citing another shipped
  file from those bodies still follows the relative rule.

The guard proves absence of that one shape and nothing more. Whether a
relative citation resolves, and whether the probe's shell looks in the right
scopes, are a reviewer's read. Like the others it is repo-local: not a
feature, no frontmatter, not a subcommand, installed nowhere.

## <a id="the-setup-guard"></a>The setup guard

The third sibling guard is `scripts/check-setup.sh`. It keeps the setup
commands — `/project-setup`, `/task-setup` and `/domain-setup` — offering every
per-project fact a shipped feature declares in
[`project-policy:`](#project-policy). Run it whenever you add or change a
`project-policy:` declaration, add a claude-md or hook feature, or edit a setup
command:

```sh
./scripts/check-setup.sh
```

It takes no arguments, reads only the frontmatter of the shipped features and
the three setup bodies, writes nothing, and exits 0 **in silence** when setup
is in step. Otherwise it exits non-zero, one line per violation, each naming
the file:

1. A spec is malformed — no `kind:` prefix, an unknown kind, or a `line:` with
   no `=`.
2. A `line:` marker, or any one of its values, appears in none of the three
   setup bodies.
3. A `vcs:` op has no `` - `git <op>`` row in `/project-setup`'s `## VCS`
   template.
4. A `section:` names no shipped claude-md feature, or `/project-setup` does
   not name it.
5. A shipped claude-md or hook feature is not named by `/project-setup`,
   whether or not anything declares it.

It proves presence by text and nothing more: whether setup explains a fact
well or writes it in the right place, and whether a feature that reads a fact
declares it, are a reviewer's read. Like the others it is repo-local: not a
feature, no frontmatter, not a subcommand, installed nowhere.

## Commit-and-push convention

Features that write files split into two groups by their default, each
exposing one flag that overrides it. The split is about *behaviour*, not
kind — commands and skills sit in both groups, and the rules below apply to
either kind unchanged:

- **Uncommitted by default.** `/context-build`, `/context-convert`,
  `/refactor-codebase`, `/refactor-tests`, `/doc-consolidate`,
  `/task-setup`, `/domain-setup` and `/project-setup`
  write their output and leave it in the working tree for review. They
  accept **`--commit`** to commit what they wrote at the end.
- **Committed by default.** `/task-add`, `/task-clean`, `/task-implement`,
  `/task-iterate`, `/context-update`, `/product-design`, `/product-roadmap`,
  `/architect`, `/production-plan`, `/pipeline-revise`, `/runbook-create`,
  `/runbook-run`, `/runbook-prune`, `/runbook-clean` and `/session-save`
  commit and push what they wrote. They accept **`--no-commit`** to write
  their changes and run no git command. Their output either advances a
  backlog or is read again by the next session, usually on another machine,
  where an uncommitted working tree helps nobody; the design skills among
  them gate the director's review inside the run.

  Every feature that commits by default also accepts a bare `--commit`,
  stripped as a silent no-op naming the default, and refuses it beside
  `--no-commit`.

`/task-review` belongs to neither group: it never commits anything, because it
never changes anything. It is read-only by contract — no edit to a source file,
a task body or a status line, no mutating `git` or `gh` command — so it has
neither `--commit` nor `--no-commit`, and the one file it may write (the opt-in
`.claude/reviews/<task>-R<round>.md` report a manual run asked for) is a
transient artifact the user owns, not output to be committed. The
`follow-ups-resolve` skill commits nothing of its own either: each item it runs
commits the way the command it runs does.

`/task-iterate` commits by default with one caller-dependent departure,
spelled out here so it is not mistaken for a bug: invoked standalone it commits
and pushes like every other member of its group, and invoked inside a
`/task-implement --review` round it commits nothing, leaving the corrected tree
for that run's own commit. The reason is `/task-implement`'s one-commit-per-task
contract — a fix commit alongside the implementation commit would be two commits
for one task. It never infers which mode it is in; the caller asserts it.

When adding a new command that writes files, follow the same rules:

- `--commit` and `--no-commit` are mutually exclusive — passing both is an
  error with a clear message.
- Stage ONLY the explicit paths the command wrote. Never use a catch-all
  (`git add -A` / `git add .` / `git add -u`).
- Make no empty commit: if the run wrote nothing, commit nothing.
- Never use hook-skipping or history-rewriting flags (`--no-verify`,
  `--amend`, `--no-gpg-sign`); surface a hook failure and let the user fix
  it. Never branch or tag. Push only via the commit-and-push protocol below.
- On a non-git VCS, honour the project CLAUDE.md `## VCS` mapping
  (e.g. git→`cm` for Plastic SCM).

Commands that run other commands follow one of two orchestrator patterns:

- **Each nested command commits its own output.** `/project-setup --commit`
  commits its own artifacts first, then invokes its nested commands with
  `--commit` so each commits its own output (`/task-setup`, `/domain-setup`
  and `/context-build`, in that order).
- **One commit at the end.** `/pipeline-revise` commits by default and owns
  the commit: every owner step runs with `--no-commit` (an arm executed by
  path, with no commit), and after the last step it stages the union of the
  paths the steps wrote and makes one commit for the whole revision. A run
  that stops part-way is left uncommitted, so every commit holds a complete
  revision.

### The push protocol

Every command that commits (whether by default or under `--commit`) also
pushes, once it has actually committed something, using this single
algorithm — author it here once; a dependent command references this
section by name rather than re-deriving it.

**Git projects only** (see the non-git exemption below):

1. **Pull at start.** Right after the command's own precondition/setup
   checks, and before any of its normal work begins, run `git pull` on the
   current branch. A conflict stops the run immediately, before any of the
   command's work happens — report the conflict output and tell the user to
   resolve manually and re-run. "Already up to date" or a clean fast-forward:
   proceed normally.
2. Do the command's own work and commit exactly as specified above
   (explicit paths only, no empty commits, no `--no-verify`/`--amend`,
   report-and-stop on commit failure).
3. **Pre-push re-sync.** Immediately before pushing, run `git pull` again —
   other commits may have landed upstream while the command was running. A
   clean fast-forward/merge: continue to push. A conflict: abort the merge,
   leave the local commit intact, do **not** push, and report that the
   commit exists locally but could not be synced — the user must resolve and
   push manually.
4. **Push.** `git push`. On failure (rejected, no upstream, no remote):
   report the exact output and stop. Never retry, never force-push.

**`--no-push` flag.** Every command that commits accepts `--no-push`, which
skips steps 1, 3 and 4 above and still commits.
- On a command committed by default, `--no-commit` implies `--no-push` —
  nothing is committed, so there is nothing to push, and the run makes no
  pull either.
- On a command uncommitted by default, `--no-push` matters only beside
  `--commit`: `--commit --no-push` commits locally and skips the sync/push
  cycle.

**Non-git VCS exemption.** When the project's CLAUDE.md defines a `## VCS`
section overriding git (e.g. Plastic SCM), skip the entire pull → re-sync →
push sequence unconditionally — only the commit (checkin) step runs. This is
a project-level fact recorded once in that project's CLAUDE.md by
`/project-setup`, not something each command re-decides per run.

## Common mistakes

- **Missing frontmatter or missing `version`.** The CLI refuses to install.
  Fix: add a complete frontmatter block.
- **`name` doesn't match filename / folder name.** Listings get inconsistent;
  resolution by name may pick the wrong file. Fix: rename one to match.
- **Forgetting to bump `version` after editing.** Users won't see the update.
  Fix: bump per the table above before committing.
- **Skill in the wrong place.** A skill must be a folder under `skills/` with
  a `SKILL.md` inside. A bare `skills/foo.md` will be ignored.
- **Editing the managed clone (`~/.chosko-llm/`) directly.** `chosko-llm upgrade`
  will refuse to fast-forward over local changes. Always edit the working repo,
  push, then `upgrade`.
- **Committing a new `scripts/*.sh` non-executable.** The proxy `exec`s
  `scripts/cmd-<sub>.sh` directly, with no `bash` prefix, so a subcommand
  tracked at `644` fails outright on any clone where `install.sh` has not
  run. Three code paths blanket-`chmod +x "$CHOSKO_LLM_HOME"/scripts/*.sh`
  (`install.sh`, `cmd-upgrade.sh`, `cmd-channel.sh`), which hides the mistake
  from users but leaves the tracked mode wrong — and it then re-dirties the
  working tree of every developer who runs the CLI against their own clone.
  Everything under `scripts/` is `755`, sourced libraries included. Fix:
  `git update-index --chmod=+x scripts/<file>.sh`.
- **Telling a shipped command/skill to read a `docs/` path at runtime.**
  `docs/` is never installed to `~/.claude/`, so the executing agent has no
  such file at hand — this creates a dangling reference the moment the
  command runs in a deployed target. Fix: inline the procedure in the
  command/skill body itself, or ship it as a `claude-md` feature if it needs
  to reach the user's global `CLAUDE.md`.
