# Tracked files under `pending/`

Read only when the mode-on check `git ls-files -- .claude/sessions/pending/`
printed anything: the repository tracks files there, and the folder's own
`.gitignore` never hides a tracked file.

Say it in one line, beside the mode-on confirmation:

```
Git tracks files under .claude/sessions/pending/ — untrack them with: git rm -r --cached -- .claude/sessions/pending/
```

- Never run that command, nor any other that changes git's index for those
  files: whether and when to untrack them is the owner's call, and the
  commit that records it is theirs.
- Read no tracked file and list none.
- The mode goes on as usual; this conversation's own pending folder is
  ignored all the same.
