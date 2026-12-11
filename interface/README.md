# interface/

How the user interfaces with the agent through the app. Every surface below
points at where it is documented in this repo. Every pointer was verified to
exist in this repo before it was written here.

## Surfaces

- **Chat** — `interface/CHATS.md`. The Main chat, native side chats, external
  1:1 and group chats, and the worker model (the agent speaking for the user
  in an external chat). Side-chat connections are documented in
  `docs/chat-connections.md`.
- **Voice** — `docs/voice.md`, and the `spoken-audio` skill
  (`skills/builtin/spoken-audio/`), for voice notes, narration, and reading
  text aloud.
- **Feed** — `docs/feed.md`. The personal newspaper: its prompt, its units,
  and how generation works.
- **Ideas** — `docs/ideas.md`. Ideas behind the Ideas tab, and the native Idea
  widget (see `ui/SKILL-UI-MAP.md` for the share-ideas mapping).
- **Goals** — `docs/goals.md`, and the `goals` skill
  (`skills/builtin/goals/`). Durable goals the user is working toward, with
  their own workspace.
- **Spaces / artifacts** — `docs/spaces.md` and `docs/artifacts.md`, plus
  `ui/` for the in-chat widget layer that sits beside them. Spaces are web
  pages and apps in the Library or sidebar; artifacts are the durable
  documents, PDFs, decks, and spreadsheets.
- **Library / files** — `docs/files-and-library.md`. The user's files, media,
  and documents, and how they are organized.
- **Media** — `docs/media.md`, and the `media-library` skill
  (`skills/builtin/media-library/`), for generating and editing images and
  video, and for searching and inspecting the user's photo library.
- **Client surfaces** — `docs/client-surfaces.md`. The app's own surfaces
  (Space widget, Home Screen widgets) and how they present the agent.
- **Devices** — `docs/devices/` (charm, gadget, glasses, home_link, mac_app,
  quest, tailscale), and the `device-data` skill
  (`skills/builtin/device-data/`), for reading cached contacts and calendar
  events from Muse storage.
- **Browser** — `docs/browser.md`. The live browser, its sessions, and how
  website visits, sign-ins, and purchases work through it.
- **Wallet / payments** — `docs/payments-and-purchases.md`. Wallets, payment
  methods, and the purchasing rules (purchasing stays with the user — see
  `memory/MEMORY.md`).
- **Notifications / alarms** — `docs/calls-texts-notifications.md`, and
  `memory/PROACTIVE_PREFERENCES.md` for what the agent may volunteer and what
  it may not.
- **Scheduling / crons / hooks** — `docs/scheduling-and-watching.md`, and
  `infrastructure/patterns/SCHEDULING.md` for the short form (crons vs hooks
  vs systemd services, polling not watching, run history over schedule).
- **Proactive messages** — the `proactive-work` skill
  (`skills/builtin/proactive-work/`) and `memory/PROACTIVE_PREFERENCES.md`.
  Proactive deliveries are decided per item (send or skip, with a reason) and
  are never a substitute for a time-critical nudge.
- **Memory** — `docs/memory.md`, and `memory/` itself: the curated memory
  file, people and groups pages, daily notes, and the alignment synthesis.

## Connections

Which accounts and services are actually connected is a dated snapshot, not
a live status page: `interface/CONNECTIONS-SNAPSHOT.md` (2026-12-10).
Re-check before relying on any entry. The full connector catalog is in
`connectors/docs/`; the two custom connectors are in `connectors/custom/`.

## The rule underneath all of it

The user reaches the agent through the Main chat first. Every other surface —
a side chat, a voice note, a Feed unit, a Space, a scheduled nudge — is a
route into or out of that conversation, not a separate agent. A reply belongs
to the chat that admitted the user message; a scheduled task delivers to the
chat that created it unless its delivery names another chat.
