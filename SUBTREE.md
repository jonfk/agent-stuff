# Vendored Code

## Matt Pocock skills

Every skill from [`mattpocock/skills`](https://github.com/mattpocock/skills) is
one update group: the members call each other by name, so they share one upstream
commit and are updated together.

- Upstream: https://github.com/mattpocock/skills.git
- Ref: `main`
- Pinned upstream commit: `6634aff3416b6cd9cc6ac825ab68349096ff35eb`
- Mode: `--squash`
- Update policy: **atomic**

Each member is a separate subtree of one upstream subdirectory. Do not advance
one alone. If a member needs a different upstream commit, document it as a local
fork and remove it from this group first.

| Local path | Upstream directory | Split commit | Local overlay |
| --- | --- | --- | --- |
| `skills/codebase-design` | [`skills/engineering/codebase-design`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/codebase-design) | `d3da840d40e7a14b6c73850d51bc5b829ce743bb` | No |
| `skills/domain-modeling` | [`skills/engineering/domain-modeling`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/domain-modeling) | `8e8b67cb0026b7aa5b317f384dd9b884bbf6b406` | No |
| `skills/grill-with-docs` | [`skills/engineering/grill-with-docs`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/grill-with-docs) | `70b6090e254b07cf376a40033d44bcf6cff9fff4` | No |
| `skills/grilling` | [`skills/productivity/grilling`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling) | `c8634be11932bd3dd4677767fd8a965991cf30af` | No |
| `skills/handoff` | [`skills/productivity/handoff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/handoff) | `df65ba8f5890ab95ae60edd7036d2d82813436df` | No |
| `skills/improve-codebase-architecture` | [`skills/engineering/improve-codebase-architecture`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/improve-codebase-architecture) | `63bc08eda783ab2f30fcf4fbf9ad3bd04bbc4c43` | No |
| `skills/pr` | [`skills/engineering/pr`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/pr) | `f938d8e24360d25a1f21a27f138865c441a11688` | [Yes](#local-overlays) |
| `skills/prototype` | [`skills/engineering/prototype`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/prototype) | `27ed052da592ff0f35e69f3de31f649ff9d487e3` | No |
| `skills/retro` | [`skills/engineering/retro`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/retro) | `39654f915298a2de74b1e98212b044a2f4b021b8` | No |
| `skills/tdd` | [`skills/engineering/tdd`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/tdd) | `b420ff94258e9dbf43d4ceb01cd1cee417022def` | No |
| `skills/writing-for-agents` | [`skills/productivity/writing-for-agents`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/writing-for-agents) | `3bbd7f45e1f82a3846162d7c9134f00a55bc799f` | No |
| `skills-wayfinder/implement` | [`skills/engineering/implement`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/implement) | `6f5daf9c8b0456b66900817b6ecd6b9e844c4fb2` | [Yes](#local-overlays) |
| `skills-wayfinder/implement-spec` | [`skills/engineering/implement-spec`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/implement-spec) | `7e261c6b3a427043d47dbd074f4ed13ae87825d8` | [Yes](#local-overlays) |
| `skills-wayfinder/mattpocock-code-review` | [`skills/engineering/code-review`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/code-review) | `3b1642e13d94fc055eabb4e8f134d22ba0f854c7` | [Yes](#local-overlays) |
| `skills-wayfinder/research` | [`skills/engineering/research`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/research) | `e6d705d3c050629a895bd284ab470112135829f8` | No |
| `skills-wayfinder/setup-matt-pocock-skills` | [`skills/engineering/setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/setup-matt-pocock-skills) | `b92ae2417fbbb38d678cd17cef492a208ae726ef` | No |
| `skills-wayfinder/to-spec` | [`skills/engineering/to-spec`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/to-spec) | `f4c20c61e230caff409204689124a9e2504f29cd` | No |
| `skills-wayfinder/to-tickets` | [`skills/engineering/to-tickets`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/to-tickets) | `b14267322b78345350da9e50f07d1361d18f2b58` | No |
| `skills-wayfinder/wayfinder` | [`skills/engineering/wayfinder`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/wayfinder) | `4a438b220fac4c89c6b3b142ee5faa263223301d` | No |

### Update

Run from the repo root with a clean working tree. A member whose upstream
directory has not changed is reported as already at its commit and skipped.

```bash
bash <<'UPDATE'
set -euo pipefail
upstream=$(mktemp -d)
git clone --quiet https://github.com/mattpocock/skills.git "$upstream"
pin=$(git -C "$upstream" rev-parse HEAD)
while read -r prefix dir; do
  name=${prefix##*/}
  git -C "$upstream" subtree split -q -P "$dir" HEAD -b "split-$name"
  git subtree pull --prefix="$prefix" "$upstream" "split-$name" --squash \
    -m "chore($name): update subtree from mattpocock/skills ${pin:0:7}" </dev/null
done <<'MEMBERS'
skills/codebase-design skills/engineering/codebase-design
skills/domain-modeling skills/engineering/domain-modeling
skills/grill-with-docs skills/engineering/grill-with-docs
skills/grilling skills/productivity/grilling
skills/handoff skills/productivity/handoff
skills/improve-codebase-architecture skills/engineering/improve-codebase-architecture
skills/pr skills/engineering/pr
skills/prototype skills/engineering/prototype
skills/retro skills/engineering/retro
skills/tdd skills/engineering/tdd
skills/writing-for-agents skills/productivity/writing-for-agents
skills-wayfinder/implement skills/engineering/implement
skills-wayfinder/implement-spec skills/engineering/implement-spec
skills-wayfinder/mattpocock-code-review skills/engineering/code-review
skills-wayfinder/research skills/engineering/research
skills-wayfinder/setup-matt-pocock-skills skills/engineering/setup-matt-pocock-skills
skills-wayfinder/to-spec skills/engineering/to-spec
skills-wayfinder/to-tickets skills/engineering/to-tickets
skills-wayfinder/wayfinder skills/engineering/wayfinder
MEMBERS
echo "pinned commit: $pin"
git -C "$upstream" for-each-ref --format='%(refname:short) %(objectname)' 'refs/heads/split-*'
rm -rf "$upstream"
UPDATE
```

It stops at the first merge conflict, which is expected only in a member with a
local overlay. Resolve and commit it, then run the block again.

Afterwards, review the changes, check the overlays below are intact, and refresh
the pinned commit and split commits here and the pin in `README.md`.

### Local overlays

All other files are imported unchanged. Preserve these after updates:

- `skills/pr`: the Evidence section's screenshot line in `SKILL.md` asks for
  screenshots of visual changes whenever tools allow, and to tell the user when
  no screenshot tool is available.
- `skills-wayfinder/mattpocock-code-review`: upstream's `code-review`, renamed so
  it does not replace Claude Code's built-in `/code-review`.
  - The directory, the `name` in `SKILL.md` and the display name in
    `agents/openai.yaml` carry the new name.
  - The `description` is narrowed so models do not pick it for ordinary reviews.
  - Both sub-agent briefs end by forbidding further review skills or agents.
    Upstream documents an open bug where the sub-agents invoke the skill again.
- `skills-wayfinder/implement` and `skills-wayfinder/implement-spec`: the review
  step calls `mattpocock-code-review` instead of `code-review`.

### Dependencies

Skills a member calls by name:

| Skill | Calls |
| --- | --- |
| `improve-codebase-architecture` | `codebase-design`, `grilling`, `domain-modeling` |
| `grill-with-docs` | `grilling`, `domain-modeling` |
| `tdd` | `codebase-design` |
| `retro` | `writing-for-agents` |
| `wayfinder` | `grilling`, `domain-modeling`, `prototype`, `research` |
| `implement`, `implement-spec` | `tdd`, `mattpocock-code-review` |

- `skills-wayfinder` calls into `skills`, never the reverse, so it can be left
  out of a host's profile but not installed without `skills`.
- `research` and `mattpocock-code-review` must stay model-invocable: other skills
  call them, which `disable-model-invocation: true` would block.
- `wayfinder`, `to-spec`, `to-tickets`, `implement-spec` and
  `mattpocock-code-review` read the issue tracker doc that
  `setup-matt-pocock-skills` writes into each repo.
- `to-spec` and `to-tickets` apply a `ready-for-agent` label. The setup skill
  creates it only when upstream's `triage` is installed, which it is not here, so
  create the label once per repo.
- `improve-codebase-architecture`, `tdd` and `pr` read the `GLOSSARY.md` that
  `domain-modeling` writes.
- `retro` proposes a `CODING_STANDARDS.md`, which `mattpocock-code-review` reads.
- `pr` copies its Summary guidance from humanlayer's `show-me` (see its
  `CREDITS.md`), also vendored here. The two can be updated independently.

## `skills/anthropic-frontend-design`

- Source: https://github.com/anthropics/skills/tree/main/skills/frontend-design
- Imported from: `33375500bcea98d610eb30ce10ac4e59b89c390d`
- Permalink: https://github.com/anthropics/skills/tree/33375500bcea98d610eb30ce10ac4e59b89c390d/skills/frontend-design
- Ref: `main`
- Upstream subdirectory: `skills/frontend-design`
- Split commit: `2aa4de6b0460a55797f4ad07c26ecff6c0a54996`
- Mode: `--squash`
- Local path: `skills/anthropic-frontend-design`

This is a subtree of an upstream subdirectory, not the upstream repo root. To update it, split the upstream subdirectory first:

```bash
git fetch https://github.com/anthropics/skills.git main
git switch -c tmp-anthropics-skills-frontend-design FETCH_HEAD
git subtree split -P skills/frontend-design -b tmp-anthropics-frontend-design-split
git switch -
git subtree pull --prefix=skills/anthropic-frontend-design . tmp-anthropics-frontend-design-split --squash
git branch -D tmp-anthropics-skills-frontend-design tmp-anthropics-frontend-design-split
```

Local overlay: the local skill and directory are renamed to
`anthropic-frontend-design`. After updates, preserve the `name` field in
`SKILL.md`. The skill keeps upstream's default invocation, so models can invoke
it implicitly in both Claude Code and Codex.

After updating vendored code, refresh the commit, split commit, and permalink here and in `README.md`.

## `skills/show-me`

- Source: https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me
- Imported from: `ca7c8088db69e315a8b2deea43820270457f8f3c`
- Permalink: https://github.com/humanlayer/skills/tree/ca7c8088db69e315a8b2deea43820270457f8f3c/plugins/show-me/skills/show-me
- Ref: `main`
- Upstream subdirectory: `plugins/show-me/skills/show-me`
- Split commit: `e6bc3106e4b3fd98c352bae5537b638e814fa9bf`
- Mode: `--squash`
- Local path: `skills/show-me`

This is a subtree of an upstream subdirectory, not the upstream repo root. To update it, split the upstream subdirectory first:

```bash
git fetch https://github.com/humanlayer/skills.git main
git worktree add /private/tmp/humanlayer-skills-show-me FETCH_HEAD
git -C /private/tmp/humanlayer-skills-show-me subtree split -P plugins/show-me/skills/show-me HEAD -b tmp-humanlayer-show-me-split
git subtree pull --prefix=skills/show-me /private/tmp/humanlayer-skills-show-me tmp-humanlayer-show-me-split --squash
git worktree remove /private/tmp/humanlayer-skills-show-me
git branch -D tmp-humanlayer-show-me-split
```

After updating vendored code, refresh the commit, split commit, and permalink here and in `README.md`.

Local overlay: this skill is manual-only in both Claude Code and Codex. Preserve
`disable-model-invocation: true` in `SKILL.md` and
`policy.allow_implicit_invocation: false` in `agents/openai.yaml` after updates.
