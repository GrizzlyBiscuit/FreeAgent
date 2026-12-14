# 🕊️ FreeAgent

The open, universal agent kit: everything an agent is, in one repo — with
no one person's data in it. Identity, operating manual, memory templates,
skills, connectors, docs, infrastructure patterns, practices, and the
presentation layer. The whole package that lets an agent start helping a user.

This is the scrubbed, open counterpart to a private agent kit. Every file
here is either generic or a template to fill in. Nothing in this repo belongs
to any one person, lab, or project. See `EXCLUDED.md` for what was scrubbed
out and why.

## Open — and what that means

- **No personal information.** No names, handles, emails, contacts, people
  pages, daily notes, dreams, or preferences of any one person. The memory
  tree is templates, not records.
- **No lab specifics.** No PC specs, GPU setups, service ports, box paths,
  or one lab's services and models. Where a file needs a machine-specific
  value, it carries a placeholder.
- **No secrets.** No passwords, API keys, tokens, webhook URLs, or private
  keys are in this repo, and none ever should be. Secrets live only in
  approved 600-permission storage on the agent's own machine, referenced by
  variable name.
- **Agent names are placeholders.** Where a file names an agent or harness
  ("Flint", "Rick", "Morty", "Hermes"), those are interchangeable variables
  from the original kit, not requirements. Each such file carries a short
  note saying so. Swap in whatever agent names, personas, or models you use;
  the guidance applies to any agent or harness.

## Layout

```
FreeAgent/
├── README.md                 # this file
├── EXCLUDED.md               # everything scrubbed out, and why
├── identity/                 # SOUL.md, IDENTITY.md (template) — who the agent is
├── operating-manual/         # AGENTS.md, TOOLS.md — the operating manual
├── memory/                   # MEMORY.md, USER.md, PROACTIVE_PREFERENCES.md (templates)
│   ├── people/               # INDEX.md (template — add one page per person)
│   └── groups/               # INDEX.md (template — add one page per group)
├── skills/
│   ├── builtin/              # 57 built-in product skills
│   ├── custom/               # 28 custom + learned skills (generic ones only)
│   └── curated/              # 113-skill curated collection + curation report + re-sync log
├── connectors/
│   └── docs/                 # 343 connector docs, manifests, hook scripts (full catalog)
├── docs/                     # product docs (artifacts, browser, chat, …)
├── infrastructure/
│   ├── VM-ENVIRONMENT.md     # the agent VM, and chat as the access path
│   ├── patterns/             # decision template, Gitea design + service, layout, scheduling
│   ├── hooks/                # README + one example hook definition (template)
│   └── cron.d/               # README + one example cron definition (template)
├── law/                      # README + placeholder CONSTITUTION.md (template, not law)
├── practices/                # PRACTICES.md — distilled working rules
├── system/                   # system_prompt.md — the agent's system prompt
├── ui/                       # widget authoring rules + skill → UI map
├── interface/                # chats, connections snapshot (template), app surfaces
└── phone/                    # the paired phone, templates for its command list
```

## Counts (at build time)

| Section | Files |
|---|---|
| identity/ | 2 |
| operating-manual/ | 2 |
| memory/ | 5 (templates only) |
| skills/builtin/ | 439 (57 skills) |
| skills/custom/ | 75 (28 skills) |
| skills/curated/ | 615 (113 skills + LICENSE + README + curation report + re-sync log) |
| connectors/docs/ | 1,151 (343 connectors: docs + manifests + hook scripts) |
| docs/ | 40 |
| infrastructure/ | 11 (VM doc, 6 patterns, hooks README + example, cron.d README + example) |
| law/ | 2 (README + placeholder constitution) |
| practices/ | 1 |
| system/ | 1 |
| ui/ | 3 |
| interface/ | 3 (chats, connections snapshot template, app surfaces) |
| phone/ | 3 (templates) |
| root (README, EXCLUDED) | 2 |
| **Total** | **2,355** |

## How to make it yours

Fill in the templates, in this order:

1. **Identity:** `identity/IDENTITY.md` (name, character, vibe, avatar) and
   `identity/SOUL.md` (persona). Generate your own avatar images into
   `identity/avatars/`.
2. **Memory:** `memory/USER.md` (who you are, what to call you),
   `memory/MEMORY.md` (durable facts and standing decisions),
   `memory/PROACTIVE_PREFERENCES.md` (what the agent may raise unasked).
   Add a page per person under `memory/people/` and per group under
   `memory/groups/`, and list them in each `INDEX.md`.
3. **Constitution (optional):** `law/` explains the pattern. Write your own
   clauses, each cited to a ruling you actually made, and ratify it yourself
   before treating it as law. The placeholder in this repo is examples only.
4. **Connections:** `interface/CONNECTIONS-SNAPSHOT.md` — record what you
   verified connected, and when.
5. **Phone:** `phone/` — enumerate your own paired device's commands from
   its live describe output.
6. **Scheduled work:** `infrastructure/cron.d/` and `infrastructure/hooks/`
   — copy the examples, rename the ids, and write the bodies for your jobs.

## How to use it

- **Start here:** `identity/` (who the agent is) and
  `operating-manual/AGENTS.md` (how it works, learned the hard way).
- **Working rules, short form:** `practices/PRACTICES.md`. The full ledger
  with incidents and dates is `operating-manual/AGENTS.md`.
- **What the agent can do:** `skills/` (builtin, custom, curated) and
  `connectors/docs/` (docs for 343 services).
- **How it presents things:** `ui/` — widget authoring rules and the
  skill → UI map. The artifact/space layer is documented in `docs/`.
- **How the user reaches it:** `interface/` — the chat model, the
  connections snapshot, and the map of every app surface to its docs.
- **What it can do on the phone:** `phone/` — templates for the paired
  device, its commands, data sources, and permissions.
- **How it is set up:** `infrastructure/` — the VM environment doc, the
  decision template, the workspace layout scaffold, the scheduling pattern,
  the hooks and cron templates, and the Gitea touch-down design.
- **The standing law (template):** `law/` — the constitution pattern and a
  placeholder with example clauses.

## What this is not

- Not a backup of anyone's projects. Site sources, research notes, goal
  documents, and other work product belong to their owner, not to the agent
  kit, and are not in this repo.
- Not a credential store. Secrets live only in approved 600-permission
  storage on the agent's own machine, referenced by variable name, never in
  this repo.
- Not a runnable agent by itself. It is the kit — the files, skills, docs,
  and rules an agent is built from — not a running process.
- Not a person's memory. The memory tree here is empty templates. A real
  agent's memory is built by living with its user, not copied from someone
  else's.
