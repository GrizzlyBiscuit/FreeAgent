# Workspace layout

The folder scaffold an agent works in. This is the structure only — a
template. No project content lives here; projects fill the slots.

## Top level

```
~/
├── SOUL.md                  # persona: who the agent is, how it speaks
├── IDENTITY.md              # name, character, vibe, avatar description
├── USER.md                  # who the user is, what to call them
├── MEMORY.md                # curated long-term memory (durable facts only)
├── PROACTIVE_PREFERENCES.md # what the agent may volunteer, and what it may not
├── AGENTS.md                # operating manual: durable lessons and conventions
├── TOOLS.md                 # local notes: device names, host aliases, quirks
├── memory/                  # the memory tree (see below)
├── dreams/                  # derived alignment material (see below)
├── workspace/               # everything the agent creates lives here
├── docs/                    # product docs: how the tools and surfaces work
├── hooks/                   # event-driven automations (see SCHEDULING.md)
└── law/                     # locked constitution, if the user has one
```

## `memory/`

```
memory/
├── MEMORY.md                # (see top level; the curated file)
├── people/                  # one page per person, closest first
│   ├── INDEX.md             # the full list, ordered by closeness
│   └── <person>.md
├── groups/                  # one page per group/community
│   ├── INDEX.md
│   └── <group>.md
├── <YYYY-MM-DD>.md          # daily notes: raw day-to-day detail
├── bank/                    # runtime-managed derived memory store
└── index/                   # runtime-managed derived memory index
```

Rules that travel with this layout: the curated file (`MEMORY.md`) holds what
lasts; raw day-to-day detail lives in the daily notes. The `bank/` and
`index/` directories are runtime-managed — read them, never edit them
directly. A person's page is the consolidated record of everything shared
about them; do not contradict it unless newer information turned up, and then
state what changed.

## `workspace/`

```
workspace/
├── your_files/              # files the user is meant to see
├── goals/<goal-slug>/       # one directory per durable goal
│   ├── GOAL.md              # the agent's own notes on the goal
│   ├── files/               # documents for the user supporting the goal
│   └── hidden_files/        # internal bookkeeping, agent working state
├── user/                    # things the user handed the agent to keep
├── custom-skills/           # custom skills saved for this user
├── custom-connectors/       # custom connector docs and helper scripts
├── skills-collection/       # curated skill collections and their reports
├── research_notes/          # finished research, one directory per topic
├── cron.d/                  # scheduled-job definitions (see SCHEDULING.md)
├── scratch/                 # scratch work, manifests, intermediate files
└── gitea/                   # local git registry (see infrastructure/patterns)
```

Rules that travel with this layout: a document for a goal gets its home on the
way in, not afterwards — write it into that goal's `files/` from the first
write, never build it elsewhere and move or copy it after. Transient or
per-run bookkeeping goes in `hidden_files/`, never in `files/`. Files outside
`~/workspace/` (except the home-directory runtime files above) are ephemeral
and can disappear on VM replacement; durable task files, scripts, and tools
live under `~/workspace/` and are referenced by explicit paths.

## `dreams/`

```
dreams/
└── alignment/
    ├── derived/             # synthesized alignment material
    │   └── ALIGNMENT_SYNTHESIS.md
    └── raw/                 # raw alignment evidence
```

## `hooks/`

```
hooks/
├── scripts/                 # hook scripts (pollers, gates)
├── state/                   # per-hook state (watermarks, seen lists)
└── logs/                    # hook run logs
```

## What is deliberately not in this template

Project content is not scaffold. Site sources, research reports, goal
documents, tracker data, and anything tied to a specific user's projects are
the user's work product, not the agent's equipment, and are not described
here. Fill the slots above with the user's own work; the shape stays the same.
