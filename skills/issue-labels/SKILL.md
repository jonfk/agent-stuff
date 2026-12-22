---
name: issue-labels
description: Standard GitHub issue labels. Use when creating or labelling a GitHub issue, including when another skill does it.
---

| Label | Color | Description |
| --- | --- | --- |
| `bearings` | `0e8a16` | Where a project stands and what comes next |
| `epic` | `fbca04` | Parent issue for a larger effort or feature |
| `ready-for-agent` | `0052cc` | Fully specified and ready for an agent to pick up |
| `wayfinder:map` | `5319e7` | Index of a multi-session planning effort |
| `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task` | `d4c5f9` | Wayfinder decision ticket |

Before applying one of these in a repo for the first time, create it. The same command corrects an existing label's color and description:

```sh
gh label create <label> --color <color> --description "<description>" --force
```

- Link an epic's issues to it as GitHub sub-issues.
- `wayfinder:` labels belong to the `wayfinder` skill, and its issues carry no others.
- For anything else, use a label the repo already has, such as `bug` or `enhancement`.
- In a repo the user doesn't own, use only the labels it already has.
