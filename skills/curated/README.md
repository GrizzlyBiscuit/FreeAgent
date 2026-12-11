# skills

A verified, deduplicated collection of agent skills, curated to seed the
[Metaforge](https://github.com/example/metaforge) harness build — so the
harness ships with real abilities from day one instead of starting from an
empty folder.

Each skill is a folder containing a `SKILL.md` (the Agent Skills standard
format) plus its supporting files, copied as a full folder tree — never
`SKILL.md` alone.

## Sources

Skills were collected from six sources:

| Source | Repository |
|---|---|
| anthropics/skills | https://github.com/anthropics/skills |
| vercel-labs/skills | https://github.com/vercel-labs/skills (skills live in https://github.com/vercel-labs/agent-skills) |
| Sculta | https://github.com/wrong-nebula/sculta |
| OpenClaw | https://github.com/openclaw/openclaw |
| mattpocock/skills | https://github.com/mattpocock/skills |
| superpowers | https://github.com/obra/superpowers |

## Curation

**218 skills considered, 114 kept, 104 dropped.**

| Source | Considered | Kept | Dropped |
|---|---|---|---|
| anthropics | 20 | 16 | 4 |
| vercel | 5 | 1 | 4 |
| mattpocock | 40 | 33 | 7 |
| superpowers | 15 | 12 | 3 |
| Sculta | 1 | 1 | 0 |
| OpenClaw | 137 | 51 | 86 |

The largest cut is OpenClaw: 86 of its 137 skills are OpenClaw-internal,
written against tools that do not exist outside OpenClaw (`message`,
`knowledge_*`, `wiki_*`, `feishu_doc`, `tavily_*`, `show_widget`, `browser`,
`lobster`, `crabbox`, `diffs`, `canvas`, Control UI, Gateway). The 51 kept
OpenClaw skills are mostly thin CLI wrappers plus a few general ones.

## Verification

Every skill was verified before it was kept:

- **Frontmatter valid on all 218** — every `SKILL.md` parses with a name and
  description. Zero failures.
- **Supporting files present** — every file a skill references inside its own
  folder was checked to exist; no kept skill is missing a supporting file.
- **Full folder trees** — each kept skill was copied with its complete folder
  (`scripts/`, `references/`, `agents/`, `assets/`, …), so cross-file
  references inside a skill keep working.

## Deduplication

Skills that appeared in more than one source were kept once. Only 3 name
collisions across all six sources, all resolved:

- `skill-creator`: anthropics (with eval tooling) over OpenClaw's
  OpenClaw-only version
- Test-driven development: superpowers `test-driven-development` over
  mattpocock `tdd`
- Debugging: mattpocock `diagnosing-bugs` over superpowers
  `systematic-debugging`

## Re-sync pass

After curation, the collection was re-synced so it is self-contained (51 edits
across 25 files):

- References to dropped skills were re-pointed at their kept equivalents
  (`/tdd` → `/test-driven-development`,
  `systematic-debugging` → `diagnosing-bugs`, and so on).
- References with no kept equivalent were removed or reworded.
- Cross-skill `../<skill>` paths were checked to resolve in this flat layout.

A final scan confirms zero references to dropped skill names and zero
references to files that do not exist in the collection.

## Licenses and attribution

Individual skills retain their **original licenses and attribution** — this
collection does not relicense anyone's work. Where a skill ships its own
license file, it is preserved in place inside that skill's folder
(`<skill>/LICENSE.txt`); those per-skill licenses govern the individual
skills. The MIT license at the root of this repository covers the collection
itself (the curation, this README, and the assembly).
