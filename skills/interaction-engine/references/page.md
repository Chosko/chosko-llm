# The project page

Authority for: the project page's identity, its URL cache, find-or-create,
the adoption of a legacy dashboard artifact, the shell republish, the
database layout and its write convention, the page's limits and its failure
contract.

Read by any feature that owns a tab on the page, at the point it first needs
the page in a run; followed by that run's main session from then on.

---

## Who touches the page

- Only a run's main session reads or writes the page. A subagent — a step
  agent, a delegated agent, a reviewer — never calls an artifact tool on it.
- **An agent writes only to a page its user owns.** On a page it does not
  own, an agent writes answers and nothing else. Rounds, tabs, interviews
  and `meta/page` are written only by the owner's own runs. This is a
  convention, not an enforced rule: the page keeps the platform's default
  database access, and the people the owner shares it with are trusted.

## Identity

- **Title:** `Pipeline <repo>`.
- **`<repo>`:** the repository name of the `origin` remote
  (`git remote get-url origin`), taken the same way from the ssh form
  (`git@host:owner/name.git`) and the https form
  (`https://host/owner/name.git`): the last path segment, a trailing `/` and
  `.git` stripped, lower case. With no `origin` remote, the project folder's
  name, lower case.
- The page is searched among the user's **own** artifacts only (`rel: mine`
  in `list_artifacts`), never ones shared with them. A collaborator's run
  finds or creates a page of its own.

## The URL cache

- One file per page: `<home>/interaction-engine/<repo>/url`, `<home>` being
  the user scope, `${CLAUDE_HOME:-$HOME/.claude}`, whichever scope this
  skill is installed in. It holds the page's URL and nothing else.
- It only speeds the lookup and is never trusted over the identity: a cached
  URL is used only once the artifact behind it checks out (Find-or-create,
  step 1).
- Nothing is written in the project and nothing is committed.

## Find-or-create

Once per run, before the run's first write to the page. Compute `<repo>` and
the title, then take the first step that yields a page and write its URL to
the cache:

1. **Cache.** If the cache file exists, `get_artifact` on its URL. The page
   is that artifact when the call answers, its title is the page title, and
   `read_declaration` shows it declares `db`. Otherwise go on.
2. **Search.** `list_artifacts` with `query: "Pipeline <repo>"`; keep the
   `rel: mine` entries whose title is exactly the page title, and
   `read_declaration` each. One that declares `db` is a page; one that does
   not is a legacy dashboard artifact (step 3).
   - With several pages, the oldest is the page: the earliest
     `meta/page.created` (`db_get`), a page without it ranking after those
     with it, and the earliest `updated_at` breaking what is left. Name the
     others in one line — `Several project pages found; using <url>, not
     <url>, <url>.` — and never write to them.
3. **Adopt.** A legacy dashboard artifact is titled `Pipeline <folder>`,
   `<folder>` being the project folder's name as the dashboard writes it,
   case kept. It is one step 2 found without `db`; or, where that title
   differs from the page title, one `list_artifacts` with
   `query: "Pipeline <folder>"` returns as a `rel: mine` entry titled
   exactly `Pipeline <folder>` whose `read_declaration` shows no `db`. Of
   several, the one with the earliest `updated_at` is adopted. It becomes
   the page:
   1. `read_declaration`, then `declare_capabilities` with the page's
      declaration (§ *The declaration*) on the version it returned;
   2. copy the shell to the scratchpad (§ *Publishing the shell*) and
      `publish_files` it as `index.html` to that artifact, on the version
      the declaration produced, with `title: "Pipeline <repo>"`; patch mode
      keeps the dashboard's own files;
   3. write `meta/page` (§ *The database*), `created` being now.
   Where the two titles are equal, adoption is the same three steps with no
   rename.
4. **Create.** Copy the shell to the scratchpad, `publish_files` it as
   `index.html` with `title: "Pipeline <repo>"` and `icon: "chart"`, then
   `declare_capabilities` on the version the publish returned, then write
   `meta/page` with `created` being now. Give the link once in chat.

A page found in step 1 or 2 is read once (`read_artifact`) before this
session's first publish to it.

## The declaration

`{"db": {}, "comments": {}, "user": {}}` — the database at the platform's
default access, the full comments grant for the questions view's Send, and
`user` for the answerer's id. A capability another tab owner declares is
kept: read the current declaration and add to it, never replace it.

## Publishing the shell

- The shell is `../assets/page.html`. Its version is the `content` of its
  `<meta name="page-shell" content="<n>">` tag, an integer.
- The artifact tools publish only files under the session's working
  directories or its scratchpad, and the working tree is never the place:
  copy the shell to `<scratchpad>/project-page/<repo>/index.html` and
  publish that copy. A session with no scratchpad cannot publish: a page
  failure.
- **Shell republish.** After find-or-create, `db_get` `meta/page`. Only
  when the shipped shell's version is greater than its `shell`:
  `publish_files` the copy as `index.html` in patch mode, then `db_write`
  `update` `meta/page`'s `shell` with its `ifVersion`. Patch mode keeps
  every view file another feature added; database documents survive every
  publish.
- **Views.** The questions view, for tabs of kind `interview`, is part of
  the shell. Any other kind's view is a file its owning feature adds to the
  artifact as `views/<kind>.js` with `publish_files` in patch mode, and
  records as `meta/page.views.<kind>` with a `db_write` `merge`. The shell
  loads it by that path; a view file calls
  `window.pageViews.register("<kind>", { render(host, tab, ctx) })`, where
  `host` is the tab's element, `tab` its `tabs/<id>` document and `ctx`
  holds `db`, `user` and `comments`.

## The database

Paths with an even number of segments are documents.

| Path | Fields | Written by |
| --- | --- | --- |
| `meta/page` | `shell` — the live shell's version; `views` — `{<kind>: <version>}` for each view file; `schema` — the data schema version, `1`; `created` — ISO time of the page's creation | find-or-create, the shell republish, a view's owner |
| `tabs/<id>` | `kind` — `interview` or `progress`; `title`; `order` — a number, higher is newer; `badge` — a progress tab's short badge text | the feature that owns the tab |
| `interviews/<id>` | `kind` — the consumer; `target` — what is being decided; `status` — `open` or `closed` | the interview protocol |
| `interviews/<id>/rounds/r<n>` | `n`; `lead`; `settled` — one line per decision earlier rounds settled; `noteAnswers` — `[{q, text}]`, answers to notes that were questions; `questions` — `[{id, label, title, short, long, options: [{key, text}], recommended, why, assumes}]`, `long` behind the More fold and present only when the question has one, `assumes` the option a draft assumes when the draft depends on it; `draft` — `[{name, text}]`; `draftHash` | the interview protocol |
| `interviews/<id>/answers/r<n>-<question id>` | `choice`; `note`; `answerer` — the `user` id; `at` — ISO time; `previous` — the same four fields of the answer an answer by a different answerer overwrote | the page, as people answer |

- An interview tab's id is its interview's id. Interview ids name the
  consumer and subject: `architect-<slug>`, `product-design`,
  `runbook-<runbook id>-step-<n>`.
- A shell renders only data whose `meta/page.schema` it knows; a change
  that breaks a reader raises `schema`.
- **Limits:** a page holds up to 100 MB, a document up to 256 KiB. A write
  refused for size is a page failure.

## When something fails

- Any page failure — a tool absent or refusing, a database that does not
  answer, a limit reached — is one line naming what failed, and the run
  goes on as if that page step had not been asked for. A page failure
  never fails, pauses or delays a run; never retry it in a loop.
- What a feature does after the line — the questions it moves to chat, the
  view it stops refreshing — is that feature's own protocol.
