# Skills collection — curated report

Curated for Metaforge's `/skills` collection. Local curation only: no GitHub repo created, nothing pushed, nothing installed, home PC untouched.

> **Note on names:** "Morty" (mentioned below) is a placeholder name from the original kit, an interchangeable variable, not a requirement. Swap in whatever agent name, persona, or model you use.

**Date:** 2026-12-09/10 (clones pulled 2026-12-09; OpenClaw clone finished 2026-12-10 ~00:55 UTC)
**Work area:** `~/workspace/skills-collection/` — sources in `sources/`, report here, curated directory pending (see Status).

## Status: curated directory NOT yet assembled

The copy step that assembles `~/workspace/skills-collection/curated/` (one folder per kept skill, SKILL.md + supporting files) is **blocked on the user's go-ahead**. Execution-risk security notices prohibit running git commands inside the clones and copying files into home/config/repo/PATH/tools locations. Read-only text analysis was permitted; the copy is not. **Nothing has been copied yet.** When approved, the copy step is mechanical: for each KEEP row below, copy its full skill folder tree from the source clone into `curated/<skill-name>/`.

## Totals

| | Count |
|---|---:|
| Skills considered (every SKILL.md across 6 sources) | **218** |
| Kept | **114** |
| Dropped | **104** |

| Source | Considered | Kept | Dropped |
|---|---:|---:|---:|
| anthropics | 20 | 16 | 4 |
| vercel | 5 | 1 | 4 |
| mattpocock | 40 | 33 | 7 |
| superpowers | 15 | 12 | 3 |
| sculta | 1 | 1 | 0 |
| openclaw | 137 | 51 | 86 |

## How verification worked

For every SKILL.md: frontmatter parsed (must have `name` + `description`), body word count (non-trivial = real content, not a stub), and relative links/referenced files checked for resolution inside the skill folder.

- **Frontmatter: 218/218 valid.** Every skill across all six sources parses with a name and description. Zero frontmatter failures.
- **Reference check is conservative and noisy.** It flags bare filenames mentioned in prose (`merge_runs.py`), glob patterns (`*.py`), template placeholders (`{lang}/claude-api/batches.md`, `agents/<agent-name>/agent.md`), example filenames (`a.py`, `app.py`), and output files the user generates (`benchmark.json`). Every flagged reference in a KEPT skill was manually re-checked: the file exists in the skill folder tree (usually under `scripts/`, `examples/`, or a per-language subdirectory), or the flag is a prose example / template / output, not a link. **No genuinely missing supporting file was found in any kept skill.**
- **The one template:** anthropics `template/SKILL.md` is a 4-word template, not a skill — dropped.
- **One-line aliases (kept, noted):** mattpocock `grill-me` (6 words) and `grill-with-docs` (9 words) are deliberate user-invokable shortcuts that call the Skill tool with `grilling` / `grilling` + `domain-modeling`. They are not stubs.

## Dedupe decisions (the judgment calls)

Name collisions across sources were rare — only three names collide (see below). Most dedupe was purpose-based, not name-based.

1. **skill-creator — keep anthropics, drop openclaw.** Anthropics: 5,151 words, full eval tooling (`scripts/`, `eval-viewer/`). OpenClaw: 311 words, uses the OpenClaw-only `skill_workshop` tool. Canonical source wins.
2. **TDD — keep superpowers `test-driven-development`, drop mattpocock `tdd`.** Superpowers is the more complete, enforcement-grade version.
3. **Debugging — keep mattpocock `diagnosing-bugs`, drop superpowers `systematic-debugging`.** The mattpocock feedback-loop methodology is distinctive; the superpowers version adds nothing over it.
4. **`implement-spec` / `subagent-driven-development` / `executing-plans` — keep all three.** Different mechanisms and triggers (spec-driven implementation vs delegating to subagents vs executing a written plan); overlap noted, not duplication.
5. **`writing-shape` over `writing-beats`** (near-duplicate); **`handoff` over `claude-handoff`** (Claude-specific duplicate).
6. **Vercel `pr-labeling` x2 / `triage` x2 — drop all four.** Identical / near-identical copies of repo-specific automation for the skills CLI repo itself. (Vercel `triage` is a different skill from mattpocock `triage`, which is kept.)
7. **OpenClaw — 86 of 137 dropped as OpenClaw-internal.** OpenClaw ships its own dev/QA/release/ops skills (`.agents/skills/`, `custodian-skills/`) and extension skills (`extensions/`) that are written against OpenClaw-only tools (`message`, `knowledge_*`, `wiki_*`, `feishu_doc`, `tavily_*`, `show_widget`, `browser`, `lobster`, `crabbox`, `diffs`, `canvas`). Those tools do not exist outside OpenClaw, so the skills cannot work in Metaforge. Kept from OpenClaw: 43 user-facing CLI/service wrappers from `skills/` plus 8 general skills that happen to live in `.agents/skills/` (the `*crawl` archive CLIs, `discord-user-post`, `pr-simplify`, `test-audit`).

Name collisions across sources:

| Name | Sources | Resolution |
|---|---|---|
| `skill-creator` | anthropics, openclaw | Keep anthropics; drop openclaw (see #1) |
| `pr-labeling` | vercel x2 | Drop both (identical copies, repo-specific) |
| `triage` | mattpocock, vercel x2 | Keep mattpocock; drop both vercel copies (repo-specific) |

## Caveats recorded for the copy step

- **Copy full skill folder trees, never SKILL.md alone.** Superpowers cross-skill refs (`../requesting-code-review/code-reviewer.md`, `../using-superpowers/references/*`) resolve in-repo but break if a skill folder is copied alone. Same for any skill with `scripts/`, `references/`, `examples/`, or `assets/` subdirectories (notably anthropics `claude-api`, `docx`, `pptx`, `xlsx`, `skill-creator`; OpenClaw `knowledge-*` are dropped so their 17–27-file trees do not come along).
- **Stale references inside kept skills (do not fix silently — flag for the copy step):**
  - `ask-matt` (mattpocock router) still routes to dropped `implement`, `tdd`, `setup-matt-pocock-skills` — needs a re-sync pass; its own AGENTS.md says a stale router lies.
  - `using-superpowers` (bootstrap) references dropped `systematic-debugging`; equivalent in the collection is `diagnosing-bugs`.
  - `implement-spec` calls `tdd` by name; the collection's TDD is `test-driven-development`.
  - Several mattpocock skills reference repo-root `GLOSSARY.md` / `CODING_STANDARDS.md` / `AGENTS.md`, which are not part of any skill folder and will not be copied with the skill. `GLOSSARY.md` is referenced by `ask-matt`, `diagnosing-bugs`, `pr`, `code-review`, `retro`, `domain-modeling`, `improve-codebase-architecture`, `wait-what`. The collection should either ship a shared glossary or accept dangling refs.
  - `chief-of-staff` and `implement-spec` use `../<skill>` relative paths that assume the mattpocock repo layout; they break in a flat `curated/<skill>/` layout.
  - OpenClaw `openai-whisper-api` and `sherpa-onnx-tts` mention `~/.openclaw/openclaw.json` for API-key config; env vars work instead. `gh-issues` mentions `OPENCLAW_CONFIG_PATH`; plain `gh` auth works instead.
  - OpenClaw `pr-simplify` references OpenClaw root AGENTS.md sections; `test-audit` references OpenClaw test docs and the `openclaw-testing` proof policy. The methodologies are general; the references are host-specific.
- **Beta flags:** 7 kept mattpocock skills are from the `in-progress` bucket (public, feedback wanted, **not shipped in the plugin** upstream): `chief-of-staff`, `loop-me`, `perfect-docs`, `setup-ts-deep-modules`, `software-factory`, `writing-fragments`, `writing-shape`. Flag them beta in the collection.
- **Misc flags:** 2 kept mattpocock skills are from the `misc` bucket (rarely used, not promoted upstream): `git-guardrails-claude-code`, `setup-pre-commit`.
- **Superpowers bootstrap:** per its AGENTS.md, `using-superpowers` must load at session start or the superpowers skills are dead weight. Skills are behavior-shaping code, not prose; upstream reports a 94% PR rejection rate for code written without them.
- **OpenClaw kept skills are mostly thin CLI wrappers.** Each requires its tool installed; the install command is in the skill's frontmatter `metadata.openclaw.install` (brew/go/npm/uv). They carry OpenClaw-flavored frontmatter metadata (emoji, requires, install) — harmless, and the install info is useful.
- **Sculta** is a standalone SKILL.md at the repo root (14,366 bytes, 1,949 words), no supporting files. Already installed on the box (Morty, Dec 9) and in the VM via npx.

## Full inventory — every skill considered

Size = SKILL.md bytes. Words = body word count (frontmatter excluded). Refs = flagged references from the conservative checker (see Verification above; all flagged refs in kept skills were manually re-checked).

| Skill | Source | Size | Words | Refs flagged | Decision | Reason |
|---|---|---:|---:|---:|---|---|
| academy-guide | anthropics | 7755 | 1039 | 1 | DROP | Vendor-specific: written for Claude Academy, not general use. |
| algorithmic-art | anthropics | 19769 | 2707 | 0 | KEEP | Keep |
| brand-guidelines | anthropics | 2235 | 285 | 0 | DROP | Vendor-specific: Anthropic brand guidelines, not general use. |
| canvas-design | anthropics | 11939 | 1693 | 0 | KEEP | Keep |
| claude-api | anthropics | 114980 | 16080 | 35 | KEEP | Keep |
| discernment-nudge | anthropics | 10592 | 1578 | 0 | KEEP | Keep |
| doc-coauthoring | anthropics | 15815 | 2404 | 2 | KEEP | Keep |
| docx | anthropics | 7488 | 927 | 2 | KEEP | Keep |
| frontend-design | anthropics | 9390 | 1477 | 0 | KEEP | Keep |
| internal-comms | anthropics | 1511 | 151 | 0 | DROP | Org-specific: internal Anthropic communications, not general use. |
| mcp-builder | anthropics | 11129 | 1335 | 3 | KEEP | Keep |
| pdf | anthropics | 8058 | 927 | 0 | KEEP | Keep |
| pptx | anthropics | 28365 | 4199 | 5 | KEEP | Keep |
| skill-creator | anthropics | 33168 | 5151 | 15 | KEEP | Keep |
| slack-gif-creator | anthropics | 7841 | 1057 | 0 | KEEP | Keep |
| template-skill | anthropics | 140 | 4 | 0 | DROP | Template, not a skill: 4-word body ('...'), no content. |
| theme-factory | anthropics | 3124 | 433 | 0 | KEEP | Keep |
| web-artifacts-builder | anthropics | 3087 | 399 | 0 | KEEP | Keep |
| webapp-testing | anthropics | 3913 | 466 | 3 | KEEP | Keep |
| xlsx | anthropics | 9770 | 1335 | 1 | KEEP | Keep |
| ask-matt | mattpocock | 12621 | 1943 | 1 | KEEP | Keep (router; STALE REFS: still routes to dropped implement, tdd, setup-matt-pocock-skills — needs a re-sync pass) |
| chief-of-staff | mattpocock | 4470 | 714 | 5 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| claude-handoff | mattpocock | 1424 | 190 | 0 | DROP | Claude-specific duplicate of handoff (kept). |
| code-review | mattpocock | 6706 | 1016 | 2 | KEEP | Keep |
| codebase-design | mattpocock | 6446 | 806 | 0 | KEEP | Keep |
| diagnosing-bugs | mattpocock | 8664 | 1403 | 1 | KEEP | Keep |
| domain-modeling | mattpocock | 3426 | 470 | 2 | KEEP | Keep |
| git-guardrails-claude-code | mattpocock | 2313 | 257 | 4 | KEEP | Keep (misc bucket — rarely used, not promoted upstream) |
| grill-me | mattpocock | 157 | 6 | 0 | KEEP | Keep (one-line user-invokable alias; delegates to grilling / domain-modeling) |
| grill-with-docs | mattpocock | 247 | 9 | 0 | KEEP | Keep (one-line user-invokable alias; delegates to grilling / domain-modeling) |
| grilling | mattpocock | 1921 | 276 | 0 | KEEP | Keep |
| handoff | mattpocock | 1136 | 151 | 0 | KEEP | Keep |
| implement | mattpocock | 675 | 94 | 0 | DROP | Thin glue (94 words); implement-spec covers the mechanism. |
| implement-spec | mattpocock | 2985 | 451 | 0 | KEEP | Keep (STALE REF: calls tdd by name; collection TDD is test-driven-development) |
| improve-codebase-architecture | mattpocock | 5967 | 864 | 1 | KEEP | Keep |
| loop-me | mattpocock | 2522 | 383 | 2 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| migrate-to-shoehorn | mattpocock | 2795 | 385 | 0 | DROP | Single-library migration (misc bucket); not a general skill. |
| perfect-docs | mattpocock | 4892 | 699 | 0 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| pr | mattpocock | 4169 | 546 | 1 | KEEP | Keep |
| prototype | mattpocock | 2603 | 398 | 0 | KEEP | Keep |
| research | mattpocock | 832 | 94 | 0 | KEEP | Keep |
| retro | mattpocock | 4379 | 667 | 4 | KEEP | Keep |
| scaffold-exercises | mattpocock | 3589 | 407 | 3 | DROP | Tied to ai-hero-cli lint (misc bucket); not a general skill. |
| setup-matt-pocock-skills | mattpocock | 7445 | 1073 | 10 | DROP | Install shim for the mattpocock collection; this collection IS the install. |
| setup-pre-commit | mattpocock | 2258 | 294 | 2 | KEEP | Keep (misc bucket — rarely used, not promoted upstream) |
| setup-ts-deep-modules | mattpocock | 7699 | 1098 | 12 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| software-factory | mattpocock | 6110 | 922 | 0 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| tdd | mattpocock | 3629 | 549 | 1 | DROP | Duplicate: superpowers test-driven-development kept instead (more complete, enforcement-grade). |
| teach | mattpocock | 9733 | 1496 | 6 | KEEP | Keep |
| to-questionnaire | mattpocock | 2904 | 447 | 1 | KEEP | Keep |
| to-spec | mattpocock | 3043 | 462 | 0 | KEEP | Keep |
| to-tickets | mattpocock | 5775 | 861 | 1 | KEEP | Keep |
| triage | mattpocock | 6558 | 962 | 2 | KEEP | Keep |
| wait-what | mattpocock | 396 | 44 | 2 | KEEP | Keep |
| wayfinder | mattpocock | 12256 | 2007 | 1 | KEEP | Keep |
| wizard | mattpocock | 4123 | 621 | 0 | KEEP | Keep |
| writing-beats | mattpocock | 4855 | 826 | 0 | DROP | Near-duplicate of writing-shape (kept). |
| writing-for-agents | mattpocock | 10886 | 1757 | 3 | KEEP | Keep |
| writing-fragments | mattpocock | 3558 | 580 | 0 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| writing-shape | mattpocock | 5922 | 1008 | 0 | KEEP | Keep (BETA: in-progress bucket — public, feedback wanted, not shipped in the plugin) |
| 1password | openclaw | 6834 | 967 | 0 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| acp-router | openclaw | 9901 | 1364 | 1 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| add-model-provider | openclaw | 4189 | 553 | 0 | DROP | OpenClaw operations: operates an OpenClaw gateway (model providers, channels, cloud images, diagnosis). |
| agent-transcript | openclaw | 2702 | 347 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| apple-notes | openclaw | 1979 | 220 | 0 | KEEP | Keep |
| apple-reminders | openclaw | 3052 | 368 | 0 | KEEP | Keep |
| auto-qa | openclaw | 13876 | 1853 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| autoreview | openclaw | 1182 | 124 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| bear-notes | openclaw | 2753 | 310 | 0 | KEEP | Keep |
| block-kit | openclaw | 2496 | 340 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| blogwatcher | openclaw | 1417 | 119 | 0 | KEEP | Keep |
| blucli | openclaw | 1062 | 81 | 0 | KEEP | Keep |
| browser-automation | openclaw | 14443 | 2085 | 1 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| camsnap | openclaw | 1825 | 194 | 1 | KEEP | Keep |
| canvas | openclaw | 963 | 109 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| channel-message-flows | openclaw | 1435 | 149 | 5 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| claw-score | openclaw | 5723 | 703 | 8 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| clawdtributor | openclaw | 3970 | 547 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| clawhub | openclaw | 5821 | 770 | 1 | DROP | OpenClaw-specific: ClawHub registry via `openclaw skills` / `plugins` tool / Control UI. |
| clawsweeper | openclaw | 6060 | 726 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| cloud-image-bake | openclaw | 3906 | 535 | 0 | DROP | OpenClaw operations: operates an OpenClaw gateway (model providers, channels, cloud images, diagnosis). |
| coding-agent | openclaw | 10606 | 1326 | 1 | DROP | OpenClaw-specific: completion routing via `openclaw message send`, OpenClaw state dirs/config. Generic equivalent is subagent-driven-development. |
| configure-channel | openclaw | 3793 | 523 | 0 | DROP | OpenClaw operations: operates an OpenClaw gateway (model providers, channels, cloud images, diagnosis). |
| control-ui | openclaw | 7383 | 1059 | 0 | DROP | OpenClaw-specific: operates the OpenClaw Control UI (sessions/boards/widgets). |
| control-ui-e2e | openclaw | 4039 | 462 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| crabbox-apps | openclaw | 6691 | 949 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| create-blobster | openclaw | 3519 | 452 | 3 | DROP | OpenClaw-specific: Blobster avatar creation for OpenClaw agents/Templates. |
| create-template | openclaw | 9924 | 1470 | 6 | DROP | OpenClaw-specific: OpenClaw Template drafting (Control UI, ClawHub refs). |
| creative-project | openclaw | 6570 | 862 | 0 | KEEP | Keep |
| diagnose-gateway | openclaw | 2740 | 360 | 1 | DROP | OpenClaw operations: operates an OpenClaw gateway (model providers, channels, cloud images, diagnosis). |
| diagram-maker | openclaw | 2357 | 301 | 0 | KEEP | Keep |
| diffs | openclaw | 1843 | 235 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| discord | openclaw | 1706 | 198 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| discord-clawd | openclaw | 1501 | 180 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| discord-e2e | openclaw | 6420 | 820 | 3 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| discord-user-post | openclaw | 2081 | 262 | 0 | KEEP | Keep (general computer-use workflow: post as the logged-in user via the Discord desktop app; not an OpenClaw tool) |
| discrawl | openclaw | 2790 | 310 | 0 | KEEP | Keep (general CLI wrapper for the openclaw *crawl archive tools; lives in OpenClaw's internal skills dir but the tool is standalone) |
| eightctl | openclaw | 1047 | 63 | 1 | KEEP | Keep |
| facetime | openclaw | 1368 | 157 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| feishu-doc | openclaw | 2064 | 277 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| feishu-drive | openclaw | 1498 | 201 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| feishu-perm | openclaw | 1030 | 127 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| feishu-wiki | openclaw | 1375 | 187 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| gemini | openclaw | 1129 | 88 | 0 | KEEP | Keep |
| gh-issues | openclaw | 3350 | 388 | 0 | KEEP | Keep (thin CLI wrapper; mentions OPENCLAW_CONFIG_PATH for auth — gh CLI auth works instead) |
| gifgrep | openclaw | 2603 | 275 | 0 | KEEP | Keep |
| gitcrawl | openclaw | 2759 | 311 | 0 | KEEP | Keep (general CLI wrapper for the openclaw *crawl archive tools; lives in OpenClaw's internal skills dir but the tool is standalone) |
| github | openclaw | 8582 | 1181 | 1 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| gog | openclaw | 6732 | 902 | 4 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| goplaces | openclaw | 1473 | 108 | 0 | KEEP | Keep |
| graincrawl | openclaw | 1335 | 120 | 0 | KEEP | Keep (general CLI wrapper for the openclaw *crawl archive tools; lives in OpenClaw's internal skills dir but the tool is standalone) |
| healthcheck | openclaw | 2909 | 390 | 0 | DROP | OpenClaw-specific: audits/hardens OpenClaw hosts via `openclaw security audit` / `openclaw doctor`. |
| himalaya | openclaw | 1703 | 148 | 0 | KEEP | Keep |
| imsg | openclaw | 10920 | 1457 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| ios-e2e | openclaw | 8146 | 1002 | 6 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| knowledge-automation | openclaw | 4057 | 482 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-capture | openclaw | 7190 | 965 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-claim-consolidation | openclaw | 5433 | 694 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-correct | openclaw | 8004 | 1045 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-entities | openclaw | 6007 | 780 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-ingest | openclaw | 7257 | 899 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-meeting-ingest | openclaw | 11240 | 1555 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-recall | openclaw | 5480 | 722 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| knowledge-source-ingest | openclaw | 9021 | 1032 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| labs-graduation | openclaw | 3661 | 548 | 8 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| lobster | openclaw | 2763 | 339 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| mcporter | openclaw | 1612 | 125 | 1 | KEEP | Keep |
| meme-maker | openclaw | 2566 | 337 | 1 | KEEP | Keep |
| model-usage | openclaw | 2593 | 279 | 0 | KEEP | Keep |
| nano-pdf | openclaw | 1031 | 84 | 0 | KEEP | Keep |
| node-connect | openclaw | 6740 | 942 | 0 | DROP | OpenClaw-specific: diagnoses OpenClaw Control UI / node / Gateway connection failures. |
| node-inspect-debugger | openclaw | 3572 | 429 | 2 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| notcrawl | openclaw | 1149 | 106 | 0 | KEEP | Keep (general CLI wrapper for the openclaw *crawl archive tools; lives in OpenClaw's internal skills dir but the tool is standalone) |
| notion | openclaw | 3868 | 416 | 0 | KEEP | Keep |
| obsidian | openclaw | 2942 | 320 | 2 | KEEP | Keep |
| obsidian-vault-maintainer | openclaw | 1045 | 135 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| openai-whisper | openclaw | 929 | 55 | 0 | KEEP | Keep |
| openai-whisper-api | openclaw | 2269 | 166 | 3 | KEEP | Keep (thin CLI wrapper; mentions ~/.openclaw/openclaw.json for API-key config — env vars work instead) |
| openclaw-changelog-update | openclaw | 7520 | 999 | 5 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-ci-limits | openclaw | 6459 | 746 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-debugging | openclaw | 7050 | 762 | 12 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-docker-e2e-authoring | openclaw | 2341 | 317 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-live-updater | openclaw | 2330 | 293 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-parallels-smoke | openclaw | 9503 | 1358 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-performance | openclaw | 5731 | 732 | 13 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-pr-maintainer | openclaw | 8696 | 992 | 5 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-qa-testing | openclaw | 5054 | 656 | 11 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-refactor-docs | openclaw | 7575 | 1113 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-release-validation | openclaw | 3945 | 479 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-repair-sweep | openclaw | 7098 | 965 | 2 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-test-heap-leaks | openclaw | 7583 | 997 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-test-performance | openclaw | 9941 | 1214 | 13 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-testing | openclaw | 8215 | 981 | 14 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-update | openclaw | 5283 | 595 | 4 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openclaw-writing | openclaw | 4860 | 634 | 2 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| openhue | openclaw | 2435 | 317 | 0 | KEEP | Keep |
| oracle | openclaw | 4882 | 634 | 2 | KEEP | Keep |
| ordercli | openclaw | 2425 | 205 | 1 | KEEP | Keep |
| parallels-discord-roundtrip | openclaw | 2779 | 358 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| peekaboo | openclaw | 4340 | 522 | 0 | KEEP | Keep |
| plugin-sdk-impact | openclaw | 7195 | 744 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| pr-simplify | openclaw | 6251 | 909 | 1 | KEEP | Keep (general PR-simplification methodology; references OpenClaw root AGENTS.md sections — apply the host repo's rules instead) |
| proof-video | openclaw | 2811 | 330 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| prototype-openclaw-tui | openclaw | 5238 | 666 | 3 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| python-debugpy | openclaw | 2473 | 315 | 0 | KEEP | Keep |
| release-openclaw-announcement | openclaw | 4329 | 567 | 2 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| release-openclaw-ci | openclaw | 7700 | 597 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| release-openclaw-mac | openclaw | 8152 | 1047 | 2 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| release-openclaw-maintainer | openclaw | 8857 | 1024 | 2 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| release-openclaw-plugin-testing | openclaw | 6412 | 740 | 3 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| sag | openclaw | 2446 | 265 | 0 | KEEP | Keep |
| security-triage | openclaw | 6898 | 1000 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| sherpa-onnx-tts | openclaw | 4048 | 163 | 1 | KEEP | Keep (thin CLI wrapper; mentions ~/.openclaw/openclaw.json for API-key config — env vars work instead) |
| skill-creator | openclaw | 2481 | 311 | 0 | DROP | Duplicate: anthropics skill-creator kept instead (canonical, 5,151 words vs 311; OpenClaw copy also uses OpenClaw-only `skill_workshop` tool). |
| slack | openclaw | 1237 | 158 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| slack-e2e | openclaw | 6980 | 822 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| slacrawl | openclaw | 1249 | 121 | 0 | KEEP | Keep (general CLI wrapper for the openclaw *crawl archive tools; lives in OpenClaw's internal skills dir but the tool is standalone) |
| solid | openclaw | 9018 | 1019 | 7 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| songsee | openclaw | 1316 | 103 | 0 | KEEP | Keep |
| sonoscli | openclaw | 2547 | 328 | 0 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| spike | openclaw | 1891 | 257 | 1 | KEEP | Keep |
| spotify-player | openclaw | 1714 | 122 | 0 | KEEP | Keep |
| summarize | openclaw | 2140 | 197 | 1 | KEEP | Keep |
| tag-duplicate-prs-issues | openclaw | 8199 | 1258 | 1 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| tavily | openclaw | 4873 | 579 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| telegram-e2e-userbot | openclaw | 7460 | 955 | 3 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| test-audit | openclaw | 2482 | 282 | 2 | KEEP | Keep (general test-audit methodology; references OpenClaw test docs and openclaw-testing proof policy) |
| things-mac | openclaw | 3405 | 402 | 0 | KEEP | Keep (thin CLI wrapper; mentions an OpenClaw gateway host in places — the CLI itself is general) |
| tmux | openclaw | 2784 | 325 | 1 | KEEP | Keep |
| trello | openclaw | 3048 | 282 | 0 | KEEP | Keep |
| verify-release | openclaw | 3645 | 489 | 0 | DROP | OpenClaw-internal: contributor workflow for developing/releasing/testing OpenClaw itself (see .agents/skills/AGENTS.md). |
| visualize | openclaw | 9412 | 1305 | 0 | DROP | OpenClaw-specific: authors OpenClaw dashboard widgets via `show_widget`. |
| voice-call | openclaw | 1161 | 111 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| wacli | openclaw | 2651 | 281 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| weather | openclaw | 2905 | 279 | 0 | KEEP | Keep |
| wiki-maintainer | openclaw | 1842 | 256 | 0 | DROP | OpenClaw plugin skill: written against an OpenClaw extension tool (message, knowledge_*, wiki_*, feishu_doc, tavily_*, show_widget, browser, lobster, crabbox, diffs, canvas) that does not exist outside OpenClaw. |
| xurl | openclaw | 2807 | 320 | 0 | KEEP | Keep |
| sculta | sculta | 14366 | 1949 | 0 | KEEP | Keep (standalone SKILL.md, no supporting files; already installed on box and in VM) |
| brainstorming | superpowers | 15190 | 2620 | 1 | KEEP | Keep |
| diagnosing-superpowers | superpowers | 6941 | 997 | 7 | DROP | Meta-skill: diagnoses superpowers itself, not a general skill. |
| dispatching-parallel-agents | superpowers | 6078 | 843 | 0 | KEEP | Keep |
| executing-plans | superpowers | 18364 | 2953 | 2 | KEEP | Keep |
| finishing-a-development-branch | superpowers | 7781 | 1246 | 0 | KEEP | Keep |
| receiving-code-review | superpowers | 6203 | 879 | 0 | KEEP | Keep |
| requesting-code-review | superpowers | 2974 | 405 | 0 | KEEP | Keep |
| subagent-driven-development | superpowers | 19740 | 2878 | 3 | KEEP | Keep |
| systematic-debugging | superpowers | 9530 | 1436 | 0 | DROP | Duplicate: mattpocock diagnosing-bugs kept instead (feedback-loop methodology is distinctive). |
| test-driven-development | superpowers | 9578 | 1459 | 0 | KEEP | Keep |
| using-git-worktrees | superpowers | 6813 | 1035 | 0 | KEEP | Keep |
| using-superpowers | superpowers | 3192 | 465 | 0 | KEEP | Keep (bootstrap — MUST load at session start or the superpowers skills are dead weight; STALE REF: references dropped systematic-debugging, equivalent in collection is diagnosing-bugs) |
| verification-before-completion | superpowers | 3646 | 542 | 0 | KEEP | Keep |
| writing-plans | superpowers | 10335 | 1619 | 4 | KEEP | Keep |
| writing-skills | superpowers | 16738 | 2390 | 5 | DROP | Duplicate: anthropics skill-creator kept instead (canonical, eval tooling). |
| find-skills | vercel | 5472 | 788 | 0 | KEEP | Keep |
| pr-labeling | vercel | 1237 | 161 | 0 | DROP | Repo-specific automation for the skills CLI repo; identical copy also dropped. |
| pr-labeling | vercel | 1237 | 161 | 0 | DROP | Repo-specific automation for the skills CLI repo; identical copy also dropped. |
| triage | vercel | 7613 | 1097 | 1 | DROP | Repo-specific automation for the skills CLI repo; near-identical copy also dropped. |
| triage | vercel | 7502 | 1080 | 1 | DROP | Repo-specific automation for the skills CLI repo; near-identical copy also dropped. |

## Sources (clones)

- `sources/anthropics-skills/` — github.com/anthropics/skills (shallow clone)
- `sources/vercel-skills/` — github.com/vercel-labs/skills (shallow clone)
- `sources/mattpocock-skills/` — github.com/mattpocock/skills (shallow clone)
- `sources/superpowers/` — github.com/obra/superpowers (shallow clone)
- `sources/sculta/` — github.com/wrong-nebula/sculta (shallow clone; skill is a standalone SKILL.md at repo root, also present at `~/.agents/skills/sculta/SKILL.md`)
- `sources/openclaw/` — github.com/openclaw/openclaw (shallow clone, 69,059 files; skills live in `skills/` (52 user-facing), `.agents/skills/` (52 contributor), `extensions/*/skills/` (29 plugin), `custodian-skills/` (4 ops))
