# Excluded

Everything scrubbed out of FreeAgent, and why. FreeAgent is the open,
universal version of a private agent kit. Nothing here is an oversight —
each exclusion was a decision to keep one person's data out of a repo anyone
can read. If something in this list should be in a private kit, that belongs
in the private repo, not here.

## Personal information — removed, not genericized

The private kit's memory was one person's life. None of it carries over:

- The person's real name, public handle, and email addresses.
- `memory/MEMORY.md`, `memory/USER.md`, `memory/PROACTIVE_PREFERENCES.md`
  — the actual files. Replaced in this repo by empty templates showing the
  structure.
- `memory/daily/` — all daily notes. Removed entirely.
- `memory/dreams/` — all daily dream files, the alignment synthesis, the
  alignment state, and the progression history. These are reflections on one
  person's relationship with their agent. Removed entirely.
- `memory/people/` and `memory/groups/` — all people and group pages.
  Replaced by template `INDEX.md` files explaining the format.
- Any reference to the person's family, contacts, or personal commitments
  (wedding, work schedule, health, finances).

## Lab specifics — removed or genericized

The private kit was built for one particular lab. Its specifics do not
belong in a universal kit:

- PC specs, GPU setup (cards, slots, drivers), and service ports.
- Box paths (home directory paths of one machine) — replaced with
  placeholders (`/home/<user>/`) where a path is structurally needed.
- One lab's services, models, benches, and their results.
- The lab's site, tracker, and project references — replaced with generic
  placeholders or removed.
- The person's paired phone: make, model, device ID, and its live state.
  Replaced by templates in `phone/` to enumerate any paired device.
- The person's scheduled work: all actual hook definitions and cron
  definitions. Replaced by a README plus one example each in
  `infrastructure/hooks/` and `infrastructure/cron.d/`.

## The constitution — replaced by a template

The private kit's constitution governed one person's home-lab loop (23
clauses, each citing a ruling that person made). It does not transfer. This
repo's `law/` holds a README explaining the constitution pattern (clauses,
append-only hash chain, ratification by the owner, pointer block in each
agent's first-read file) and a placeholder `CONSTITUTION.md` with 2–3
example clauses marked as examples. Write your own clauses and ratify them
yourself.

## Skills removed (person-specific)

These custom skills referenced one person's tracker, lab, projects, or
agents, and had no universal value:

- `wayfinder` — the person's project-tracking system.
- `ask-matt` (both the custom copy and the curated copy) — a skill router
  named for a person, routing over a skill set that no longer exists here.
- `gitr3kt_pages_deploy` — deploy skill for one person's site.
- `verify_directive_mechanics` — verifying directives to one person's home
  agent.
- `verify_game_launch_visibly` — game-launch verification on one person's
  GPU setup.
- `recovered-skill-notes` — one person's recovered local learning notes.
- `local-discord-webhook` — Discord webhook skill wired to one person's
  channel and home-agent spool.

One custom skill was renamed to remove a person's name from it:
`setup-matt-pocock-skills` → `setup-pocock-skills` (the skill sets up a
public engineering-skills collection; only the name changed).

## Connectors removed (account-specific)

- `connectors/custom/` — both custom connectors (the person's Cloudflare
  and Discord integrations). These were account-specific. The generic
  connector catalog in `connectors/docs/` (343 connectors) is kept as-is.

## Avatar images — removed

The private kit's `identity/avatars/` held one agent's face (38 image and
video files). Removed entirely. The avatar description pattern is kept as an
example in `identity/IDENTITY.md`; generate your own images into
`identity/avatars/`.

## Secrets — never included

No passwords, API keys, tokens, webhook URLs, verification codes, card or
bank details, government IDs, or private keys are in this repo, and none ever
should be. Secret-bearing files were excluded at staging, including webhook
URLs, bearer/gateway/inbox tokens, Cloudflare service tokens, and the Gitea
config holding its internal token and JWT secret. The secret audit also
verified the finished tree carries no secret values: no webhook URL literals,
no key material, no private-key blocks, and no credential assignments with
literal values. Words like "token", "password", and "webhook" appear only as
documentation or as code that reads a value from the environment or from
600-permission storage at runtime.

## Binaries — not carried

The curated collection's binary assets (fonts, a PDF showcase, a component
bundle) and the podcast cover image are binary files. They are not in this
repo; a plain `git` push (not a text-only snapshot upload) is how binaries
land, and they were left out of this open kit. The curated skills' text is
complete without them.

## Build artifacts and runtime state — not source

- `__pycache__/` directories and `*.pyc` files.
- Python virtual environments.
- `.write-lock` files and backup duplicates of included scripts.
- Runtime spool/state directories.
- The running Gitea install (binary, database, bare repositories, logs).
  The Gitea design and restart docs are included at
  `infrastructure/patterns/`.

## Runtime-managed memory — derived, not source

- `memory/bank/` and `memory/index/` — runtime-managed derived memory
  indexes. Not useful as files in this repo.

## What was kept but scrubbed

- `operating-manual/AGENTS.md` and `TOOLS.md` — the operating manual's
  lessons are kept; the person's name, their home agent's name, their box
  paths, and their tracker references were replaced with generic roles and
  placeholders. One paragraph (the daily plan check) was rewritten as a
  generic template.
- `skills/curated/` — the curated collection is kept. The copyright holder
  was changed to a generic one, the curation report's personal references
  were genericized, and the skill router named for a person was removed.
- `infrastructure/patterns/decisions-template.html` — the interactive
  decision-page pattern is kept; the person's 26 specific items were
  replaced with 3 generic example items.
- `interface/CONNECTIONS-SNAPSHOT.md` — replaced by a template for recording
  your own verified connections.
- `infrastructure/patterns/METAFORGE-TOUCHDOWN-DESIGN.md` — the Gitea
  touch-down design is kept; the person's name and their agents' names were
  replaced with generic roles.
- `skills/curated/chief-of-staff/SKILL.md` — one example line naming a
  person was genericized to "the user".
