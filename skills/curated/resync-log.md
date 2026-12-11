# Skills collection — re-sync log

**Date:** 2026-12-10
**Scope:** `~/workspace/skills-collection/curated/` (114 skill folders), before publishing.
**Method:** scanned all 114 folders for references to the 100 dropped skill names (from `curated-report.md`), for `../<skill>` / `../../` relative links (resolution-checked against the flat layout), and for OpenClaw host paths/config (`~/.openclaw`, `OPENCLAW_CONFIG_PATH`, `OPENCLAW_STATE_DIR`). Fixed per the brief's order of preference: (a) re-point at the kept equivalent, (b) copy shared infrastructure (not needed — see below), (c) remove/reword where no kept equivalent exists.
**Result:** 51 edit operations across 25 files. Re-scan confirms zero references to dropped skill names as skill invocations/routes, zero `~/.openclaw` / `OPENCLAW_CONFIG_PATH` references, and all relative links to kept skills resolve.

## Changes

### Re-pointed at kept equivalents (a)

| File | Old ref | New ref |
|---|---|---|
| `ask-matt/SKILL.md` (7 swaps) | `/implement` (L26, L28, L30, L38, L46, L54 x2) | `/implement-spec` |
| `ask-matt/SKILL.md` (4 swaps) | `/tdd` (L30 x3, L67) | `/test-driven-development` |
| `implement-spec/SKILL.md` | Skill tool with `tdd` | Skill tool with `test-driven-development` |
| `using-superpowers/SKILL.md` | `systematic-debugging` (L28, L31) | `diagnosing-bugs` |
| `executing-plans/SKILL.md` | `systematic-debugging` (mermaid x3, L197) | `diagnosing-bugs` |
| `test-driven-development/writing-good-tests.md` | `superpowers:writing-skills` | `skill-creator` |
| `gh-issues/SKILL.md` | `coding-agent` launch rules | `subagent-driven-development` launch rules |

### Removed / reworded — no kept equivalent (c)

| File | Old ref | New text |
|---|---|---|
| `ask-matt/SKILL.md` | Precondition: run `/setup-matt-pocock-skills` before first engineering flow | Precondition now says the tracker must already be configured; the collection ships the skills, there is no install step |
| `code-review`, `implement-spec`, `to-spec`, `to-tickets`, `triage`, `wayfinder` `SKILL.md` (7 spots) | "tell the user to run `/setup-matt-pocock-skills`" | "ask the user how the tracker is configured" (plus label-vocabulary wording where the sentence named it) |
| `to-tickets/SKILL.md` | "the tracker `/setup-matt-pocock-skills` configured" | "the tracker configured for this project" |
| `test-audit/SKILL.md` | Link to `../openclaw-testing/SKILL.md#proof-policy`; "then autoreview" | "the project's proof policy for removing tests"; "then review the results before landing" |
| `test-audit/SKILL.md` | Link to `../../../docs/help/testing/writing-tests.md` (OpenClaw repo docs) | "Use the project's boundary and cost guide for writing tests" |
| `test-audit/references/audit.md` | Link to `../../openclaw-testing/SKILL.md#proof-policy`; "get final autoreview" | "the project's proof policy for removing tests"; "get a final review of the batch" |
| `gh-issues/SKILL.md` | Token lookup from OpenClaw config file (`$OPENCLAW_CONFIG_PATH`, `~/.openclaw/openclaw.json`) | Token lookup via `gh auth token` |
| `gh-issues/references/issue-fixes.md` | Claim file under `${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/` | Claim file under `${AGENT_STATE_DIR:-$HOME/.local/share}/` |
| `1password/SKILL.md` | `OPENCLAW_TMUX_SOCKET_DIR`, `openclaw-tmux-sockets`, `openclaw-op.sock` | `TMUX_SOCKET_DIR`, `agent-tmux-sockets`, `agent-op.sock` |
| `node-inspect-debugger/SKILL.md` | "OpenClaw CLI path: `node --inspect-brk openclaw.mjs ...`", "OpenClaw test path: `OPENCLAW_VITEST_MAX_WORKERS=1 ...`", "OpenClaw tips" | "CLI entrypoint: `node --inspect-brk <cli-entry.mjs> ...`", "Vitest test path: `VITEST_MAX_WORKERS=1 ...`", "Tips" |
| `tmux/SKILL.md` | Completion marker `OPENCLAW_DONE_<nonce>` | `TASK_DONE_<nonce>` |
| `openai-whisper-api/SKILL.md` | "configure it in the active OpenClaw config file (`$OPENCLAW_CONFIG_PATH`, default `~/.openclaw/openclaw.json`)" | "configure it in your harness config file" |
| `sherpa-onnx-tts/SKILL.md` | `$OPENCLAW_STATE_DIR` / `~/.openclaw/tools/...` runtime and model dirs; `STATE_DIR="${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"`; "write those resolved paths into the active OpenClaw config file" | Neutral harness state dir (`${AGENT_STATE_DIR:-$HOME/.local/share}`, e.g. `~/.local/share/tools/sherpa-onnx-tts/...`); "write those resolved paths into your harness config file" |
| `pr-simplify/SKILL.md` | "the root `AGENTS.md` sections ..." (OpenClaw root AGENTS.md) | "the host project's root `AGENTS.md` sections ..." |
| `apple-reminders/SKILL.md` (4 spots) | "OpenClaw tasks or alerts", "OpenClaw alert" | "harness tasks or alerts", "harness alert" |
| `discord-user-post/SKILL.md` | "Never use `openclaw message`, an OpenClaw agent, a Discord bot, webhook, relay, or token" | "Never use a Discord bot, webhook, relay, or token" |
| `things-mac/SKILL.md` | "`OpenClaw.app` for gateway runs" | "your agent app for gateway runs" |
| `trello/SKILL.md` | "directly from OpenClaw" | "directly from the agent" |
| `spike/SKILL.md` | Default workspace `.tmp/openclaw-spikes/<slug>` | `.tmp/agent-spikes/<slug>` |

### Shared infrastructure files (b) — not copied, with reason

The mattpocock repo-root `GLOSSARY.md` / `AGENTS.md` were **not** copied into the collection root. Evidence: zero skill files reference them by path (no `../GLOSSARY.md`, `../AGENTS.md`, or `../CODING_STANDARDS.md` anywhere in the curated tree). Every `GLOSSARY.md`, `CODING_STANDARDS.md`, and `AGENTS.md` mention in kept skills refers to the **user's project** files (e.g. "read `GLOSSARY.md` (if it exists) in the codebase", "search the repo for `CODING_STANDARDS.md`", "the repo's `AGENTS.md`"), not to collection files. The mattpocock root `GLOSSARY.md` defines the skill system's own vocabulary (Issue tracker, Issue, Decision ticket, Triage role), but no skill loads it as a file, and copying it to the collection root would make bare `GLOSSARY.md` mentions ambiguous against the user's project glossary. If the collection later wants a shared glossary, it should be a new file with a distinct name, not a copy of the repo-root one.

## Verified resolving, no change needed

- All `../<skill>/SKILL.md` paths to kept skills resolve in the flat layout (`chief-of-staff` → `retro`, `to-spec`, `to-tickets`, `implement-spec`; `executing-plans` → `using-superpowers/references/`, `subagent-driven-development/scripts/sdd-workspace` and `review-package`, `requesting-code-review/code-reviewer.md`; `subagent-driven-development/references/*` → `requesting-code-review/code-reviewer.md`, `../re-review-prompt.md`; `test-audit/references/audit.md` → `../SKILL.md`, `../CAMPAIGN.md`). The flat `curated/<skill>/` layout preserves the sibling structure these paths assume.
- `claude-api` `../../shared/...` links resolve inside the copied `claude-api/shared/` tree (62 of 69 checked relative links resolve overall).

## Intentionally left (not stale)

- **Examples, templates, and runtime patterns** that look like broken links to a naive checker but are not collection references: `domain-modeling/GLOSSARY-FORMAT.md` example glossary paths (`./src/ordering/GLOSSARY.md` etc.), `setup-ts-deep-modules` example imports (`../index`) and example README path, `wayfinder` template line (`[<closed ticket title>](link)`), `docx`/`pptx` shell working-dir commands (`../out.docx`), `skill-creator` `{outputs_dir}/../grading.json` runtime path, `claude-api` CLI-syntax examples (`../skills/pr-summary`, `../agents/summarizer.md`), `github/SKILL.md` `<sessionUrl>` template placeholder, regex fragments in Python code misread as markdown links.
- **Frontmatter `metadata: { "openclaw": ... }`** in ~40 kept OpenClaw skills (emoji, requires, install). Harmless per the curation report; the install info is useful. Left as-is.
- **Upstream repo/tool names**: `github.com/openclaw/*crawl`, `openclaw/tap/peekaboo`, octopool docs link. These are the actual upstream projects the CLI wrappers call. Left as-is.
- **Common English words colliding with dropped skill names**: `implement` (verb), `canvas` (noun), `solid` (CSS), `slack` (service name in MCP examples), `diffs` (noun), `discord` (service name), `tdd` only as the `digraph tdd_cycle` graph id. None are skill invocations. Left as-is.

## Unresolved / remaining host-specific notes (not dropped-skill refs, not missing files)

- `peekaboo/SKILL.md` "OpenClaw Bridge" section: the bridge is hosted by the OpenClaw macOS app, so this functionality is genuinely OpenClaw-only. Left intact; a harness without that bridge cannot use this part of the skill.
- `test-audit/references/audit.md` CI lines (`pnpm deadcode:dependencies` etc., `node scripts/check-changed.mjs`): OpenClaw repo CI tooling, not portable as written. Left; the audit methodology itself is general.
- `openai-whisper-api` and `sherpa-onnx-tts` JSON5 config blocks still show an OpenClaw-config-shaped `skills: { entries: ... }` structure; only the surrounding prose was neutralized. The JSON is an example shape, not a live config. Left as-is.
- `xurl/SKILL.md` example query uses `openclaw` as a search term. Harmless example. Left.
