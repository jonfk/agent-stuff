
## Skills

The repository contains 32 tracked skills: 22 broadly useful skills under `skills/`,
8 optional skills under `skills-wayfinder/`, and 2 host-specific variants under
`skills-t3/` and `skills-non-t3/`. See [Installing skills](#installing-skills) for
how each host selects them.

Codex can invoke a skill implicitly when the task matches its `description`. A
skill is manual-only in Codex when `agents/openai.yaml` sets
`policy.allow_implicit_invocation: false`; it can still be invoked explicitly
with `$skill-name`. "Implicit" means eligible for automatic selection, not that
Codex will select it for every matching prompt. See the
[official skill invocation documentation](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills).

### Matt Pocock skills

Eleven shared skills and the whole [wayfinder set](#optional-skill-sets) come from
[`mattpocock/skills`](https://github.com/mattpocock/skills). They call each other
by name, so they are one **atomic update group** pinned to one upstream commit:
update them all together. [`SUBTREE.md`](SUBTREE.md#matt-pocock-skills) has the
pin, the update command, the local overlays, and what depends on what.

### Shared skill inventory

| Skill | Codex invocation | Origin |
| --- | --- | --- |
| [`anthropic-frontend-design`](skills/anthropic-frontend-design) | Implicit | [anthropics/skills @ `3337550`](https://github.com/anthropics/skills/tree/33375500bcea98d610eb30ce10ac4e59b89c390d/skills/frontend-design); split `2aa4de6`; locally renamed |
| [`bearings`](skills/bearings) | Implicit | Local |
| [`codebase-design`](skills/codebase-design) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/codebase-design) |
| [`create-design-doc`](skills/create-design-doc) | **Manual-only** | Local |
| [`domain-modeling`](skills/domain-modeling) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/domain-modeling) |
| [`fix-with-subagents`](skills/fix-with-subagents) | **Manual-only** | Local |
| [`git-create-commit`](skills/git-create-commit) | Implicit | Local |
| [`git-propose-commit`](skills/git-propose-commit) | Implicit | Local |
| [`git-reshape-history`](skills/git-reshape-history) | **Manual-only** | Local |
| [`git-subtree`](skills/git-subtree) | Implicit | Local |
| [`grill-with-docs`](skills/grill-with-docs) | **Manual-only** | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/grill-with-docs) |
| [`grilling`](skills/grilling) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling) |
| [`handoff`](skills/handoff) | **Manual-only** | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/handoff) |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture) | **Manual-only** | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/improve-codebase-architecture) |
| [`issue-labels`](skills/issue-labels) | Implicit | Local |
| [`pr`](skills/pr) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/pr); local overlay |
| [`prototype`](skills/prototype) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/prototype) |
| [`retro`](skills/retro) | **Manual-only** | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/retro) |
| [`show-me`](skills/show-me) | **Manual-only** | [humanlayer/skills @ `ca7c808`](https://github.com/humanlayer/skills/tree/ca7c8088db69e315a8b2deea43820270457f8f3c/plugins/show-me/skills/show-me); split `e6bc310`; local manual-only policy |
| [`tdd`](skills/tdd) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/tdd) |
| [`writing-for-agents`](skills/writing-for-agents) | Implicit | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/writing-for-agents) |
| [`yt-transcribe`](skills/yt-transcribe) | Implicit | Local |

Vendored code subtree metadata and update notes live in [`SUBTREE.md`](SUBTREE.md).

### Optional skill sets

A set is installed only on hosts whose profile lists its group. `skills-wayfinder`
is on trial on `euclid`; its skills call into `skills`, so a profile that lists it
must also list `skills`.

| Skill | Codex invocation | Purpose | Origin |
| --- | --- | --- | --- |
| [`wayfinder`](skills-wayfinder/wayfinder) | **Manual-only** | Plans work too big for one session as a map of decision tickets | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/wayfinder) |
| [`research`](skills-wayfinder/research) | Implicit | Answers a question from primary sources; resolves research tickets | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/research) |
| [`setup-matt-pocock-skills`](skills-wayfinder/setup-matt-pocock-skills) | **Manual-only** | Writes a repo's issue tracker doc; run once per repo | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/setup-matt-pocock-skills) |
| [`to-spec`](skills-wayfinder/to-spec) | **Manual-only** | Turns a cleared map or a conversation into a spec | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/to-spec) |
| [`to-tickets`](skills-wayfinder/to-tickets) | **Manual-only** | Splits a spec into implementation tickets | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/to-tickets) |
| [`implement`](skills-wayfinder/implement) | **Manual-only** | Builds one ticket | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/implement); local overlay |
| [`implement-spec`](skills-wayfinder/implement-spec) | **Manual-only** | Builds a whole spec with parallel agents | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/implement-spec); local overlay |
| [`mattpocock-code-review`](skills-wayfinder/mattpocock-code-review) | Implicit | Reviews a diff against standards and spec | [mattpocock/skills @ `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/code-review); local overlay |

To use it: run `setup-matt-pocock-skills` once in the target repo, chart with
`wayfinder <idea>`, then run `wayfinder <map>` once per ticket until nothing is
left to decide. `to-spec` and `to-tickets` turn the finished map into work for
`implement` or `implement-spec`.

### Host-specific skill variants

Both variants are named `council`; a host's profile selects at most one per
harness folder.

| Skill | Codex invocation | Origin |
| --- | --- | --- |
| [`council`](skills-t3/council) | Implicit | Local; runs every member through T3 Code's orchestrator, for Claude Code or Codex in T3 Code; inspired by [t3dotgg/tstack @ `1085050`](https://github.com/t3dotgg/tstack/blob/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/council/SKILL.md) |
| [`council`](skills-non-t3/council) | Implicit | Local, Claude Code only; runs members as Claude subagents plus `codex exec`; inspired by [t3dotgg/tstack @ `1085050`](https://github.com/t3dotgg/tstack/blob/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/council/SKILL.md) |

Validate the inventory links, documented totals, and skill frontmatter with
`scripts/check_skill_inventory.py`.

### Manual-only skills

Some skills should only run when explicitly requested, usually because they are workflow-specific and would be noisy if auto-selected. Support both agent conventions:

- Claude Code: add `disable-model-invocation: true` to `SKILL.md` frontmatter.
- Codex: add `policy.allow_implicit_invocation: false` to `agents/openai.yaml`.

Keep both settings together for shared skills so manual invocation works in both tools.

## Installing skills

`~/.claude/skills` (Claude Code) and `~/.agents/skills` (Codex) are real
directories holding one symlink per skill, so each host loads only the skills
its profile selects. Harness-owned content, such as the Claude desktop app's
`synced` folder, lives there too, outside the repo.

- **Groups** are repo-root directories whose immediate children holding a
  `SKILL.md` are skills: `skills` (shared), `skills-wayfinder` (optional),
  `skills-t3` (T3 Code hosts), and `skills-non-t3` (other hosts). A subtree skill
  must stay at the path it was added under, since `git subtree` is pinned to that
  prefix.
- **[`profiles.yaml`](profiles.yaml)** maps each short hostname (`hostname -s`,
  lowercased) to the groups linked into its `claude` and `agents` targets;
  unlisted hosts use `default`. A skill name appearing in two groups for one
  target is an error.
- **`scripts/link_skills.py`** applies the profile: `--host NAME` picks another
  profile, `--home DIR` uses another home directory, and `--dry-run` prints the
  changes without making them. It owns only symlinks pointing inside this repo:
  it creates, repoints, and prunes those, and reports anything else occupying a
  skill's name as a conflict, leaving it untouched.

`just link-skills` runs `scripts/link_skills.py` and passes its arguments
through.

Edits to an existing skill are live through its link. Re-run
`just link-skills` after adding, removing, or renaming a skill, or changing
`profiles.yaml`.

### Setting up a new host

1. Install [uv](https://docs.astral.sh/uv/), and optionally [just](https://just.systems).
2. Clone this repo where it will stay. The links point into the checkout, and
   after a move `link_skills.py` treats the old links as someone else's and
   reports them as conflicts. To move it, delete the links into the old path
   (`find ~/.claude/skills ~/.agents/skills -maxdepth 1 -lname '<old path>/*' -delete`,
   where `<old path>` is the fully resolved path that `readlink` shows on any of
   the links), then run `just link-skills` from the new location.
3. If the host needs something other than `default`, add it under `hosts` in
   [`profiles.yaml`](profiles.yaml), keyed by `hostname -s` in lowercase.
4. Run `just link-skills --dry-run` to preview, then `just link-skills`. It
   creates `~/.claude/skills` and `~/.agents/skills` if they are missing; if
   either is a symlink, replace it with a real directory first.

The T3 group is selected by host, not by harness: on `euclid` and `prim`,
Claude Code or Codex run outside T3 Code also load the T3 `council`, which
needs T3 Code's orchestrator tools.

### Validation

Every run validates the whole of `profiles.yaml` and every skill any profile
selects, not only this host's profile, so a mistake made for another host is
caught where it is written. All problems are reported together, and any error
stops the run before a single link changes. `scripts/link_skills.py --check`
runs the validation alone.

Errors:

- The file is empty, is not valid YAML, has a key other than `default` and
  `hosts`, or lacks `default`.
- A key appears twice in one mapping. YAML would silently keep the last.
- A host key is not a short hostname (it has a dot, or YAML reads it as another
  type, such as `no`), or two host keys differ only by case.
- A profile lacks `claude` or `agents` (use `[]` for none), has another key, or
  lists something that is not a list of group names.
- A group is listed twice for one target, is not a directory in the repo, or
  holds no skills.
- A skill name is in two groups selected for one target.
- A `SKILL.md` has no valid frontmatter, or its `name` differs from its
  directory name.
- A target is a symlink or a file, not a real directory.

Warnings, which do not stop the run:

- A folder in a group has no `SKILL.md`, so it is not linked.
- A `skills` or `skills-*` directory is not used by any profile.

A host missing from `hosts` is not an error: the first output line says it is
not listed and is using `default`.

Tests: `scripts/test_link_skills.py`.

## Inspiration

Inspired by https://github.com/mitsuhiko/agent-stuff. I want to gather interesting skills, prompts, commands, etc.

- [web-browser skill](https://github.com/mitsuhiko/agent-stuff/blob/main/skills/web-browser/SKILL.md): Is apparently better than playwright MCP at browser interactions. Want to try it out. [permalink](https://github.com/mitsuhiko/agent-stuff/blob/063815263cb1031acfa73e12c86f01281dfac5e2/skills/web-browser/SKILL.md)
- [anthropics/skills/frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md): According to Theo from T3gg, he uses this with a prompt that asks for up to 5 unique designs when creating a new design. Something to try. [permalink](https://github.com/anthropics/skills/blob/a5bcdd7e58cdff48566bf876f0a72a2008dcefbc/skills/frontend-design/SKILL.md)
- [mattpocock's skills](https://github.com/mattpocock/skills/) Matt Pocock has a lot of pretty useful and insightful skills.
- [badlogic/pi-skills](https://github.com/badlogic/pi-skills) from the creator of Pi
