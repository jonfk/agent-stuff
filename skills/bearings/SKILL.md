---
name: bearings
description: One issue per project recording where it stands, what was last done, and what comes next. Use when the user mentions bearings, or asks to create, read, or update one.
---

A **bearings** is the one issue a project keeps so a reader can see at a glance where it stands: what the project is for, the last thing done, and the next thing to do. One project, one open bearings.

## Find it

A bearings is an open issue labelled `bearings` and titled `Bearings: <project>`, in the project's anchor repo. Most projects are one repo, which is its own anchor and lends the project its name. A project spanning several repos picks one as its anchor, and one repo can anchor several projects.

Use the issue tracker this repo documents; failing that, infer it from `git remote`. A repo with no tracker keeps its bearings in `BEARINGS.md` at its root, with the same body.

1. List the open `bearings` issues in the current repo.
2. None: search the owner's other repos for an open `bearings` issue whose Repos section lists this repo.
3. Several match: take the project the conversation names, else ask the user.
4. None anywhere: offer to create one.

## Body

```markdown
<What the project is for, in a sentence or two.>

_Updated YYYY-MM-DD_

## Status

<Where things stand.>

## Last done

<The most recent thing finished.>

## Next

<The next step.>

## Repos

<Multi-repo projects only: one repo per line, anchor first.>
```

Write for the glance. Each section is a sentence or two in plain words about outcomes: "Sign-in works end to end; billing is next." A project with parallel threads gets one bullet per thread, one sentence each. The how (code, files, commits) stays in the issues and pull requests that hold it. A link earns its place when it is the one place a reader should go next, such as a tracking issue or a spec: at most one per section.

## Maintain it

- **Create**: draft the body from the repo and the conversation, show it to the user, then publish it with the `bearings` label, creating the label if the tracker lacks it (on GitHub, as the `issue-labels` skill defines it). If the user keeps a board named `Bearings` (a GitHub Project), add the new issue to it.
- **Update**: re-read the issue right before writing, then rewrite the body in place. A finished Next becomes the new Last done. Done when every section describes today and the date says so.
- **Close** it when the project is finished or shelved, so the open bearings are the active projects.
