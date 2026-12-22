---
name: issue-labels
description: Standard GitHub issue labels. Use when creating or labelling a GitHub issue, including when another skill does it.
---

| Label | Color | Description |
| --- | --- | --- |
| `bearings` | `0e8a16` | Where a project stands and what comes next |
| `epic` | `fbca04` | Parent issue for a larger effort or feature |
| `ready-for-agent` | `0052cc` | Fully specified and ready for an agent to pick up |
| `ready-for-human` | `f66a0a` | Needs the user's decision, attention, or hands-on work |
| `wayfinder:map` | `5319e7` | Index of a multi-session planning effort |
| `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task` | `d4c5f9` | Wayfinder decision ticket |

Before applying one of these in a repo for the first time, create it. The same command corrects an existing label's color and description:

```sh
gh label create <label> --color <color> --description "<description>" --force
```

- An issue is `ready-for-agent` or `ready-for-human`, never both. For `ready-for-human`, say in the issue what the user has to decide or do; once that leaves work an agent can finish alone, swap the label.
- Link an epic's issues to it as GitHub sub-issues.
- `wayfinder:` labels belong to the `wayfinder` skill, and its issues carry no others.
- For anything else, use a label the repo already has, such as `bug` or `enhancement`.
- In a repo the user doesn't own, use only the labels it already has.
