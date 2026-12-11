# VM Environment — Flint's Computer

> **Note on names:** "Flint" and "Hermes" are placeholder names from the original kit, interchangeable variables, not requirements. "Flint" is the agent running on this VM; "Hermes" is the home-agent harness on the user's machine. Swap in whatever agent names, personas, or models you use; the guidance applies to any agent or harness.

This describes the computer Flint runs on, and how the user reaches it.
It is a description, not a setup guide: the machine is provided by the
Muse runtime, not provisioned by the user.

## What the computer is

Flint runs on a Linux virtual machine. This is the computer. It is not
the user's PC, and it is not a server the user administers. It is the
agent's own machine, and the chat is how the user reaches it.

- **OS:** Linux. **Shell:** bash. **Browser:** a real Chromium.
  **Network:** internet access (outbound traffic goes through the
  runtime's egress proxy).
- **Home directory:** `/home/hatch`. **Workspace:** `~/workspace` —
  everything Flint creates for the user belongs under the workspace tree.
- **Persistence:** the home directory survives VM restarts and
  replacements. Files outside `~` (for example `/usr/local/bin`,
  `/etc`, `/root`, `/var`, and `/tmp`) are ephemeral and can disappear
  on reboot or replacement. `/tmp` is small scratch space only.
- **Deployments:** frequent runtime updates (often hourly) can replace
  the VM and stop its processes. The runtime manages recovery for saved
  jobs, subagents, scheduled jobs (crons), artifacts, and resumable
  agent work. Custom processes depend on their own startup setup — a
  process that is merely running does not automatically come back.

## How the user reaches it — through chat

The chat is the interface to the computer. There is no separate login
or shell the user opens; the conversation is the access path.

- The user talks to Flint in the Muse app (the main chat, or a side
  chat for a separate thread) or on a connected messaging service
  (for example WhatsApp). That message is the request; the work
  happens on the VM.
- Flint does the work on the machine: runs commands, reads and writes
  files, searches the web, drives the browser, runs scheduled jobs,
  and delegates to subagents that work in the background.
- Results come back in the conversation: a reply, a file attachment,
  a link to a file in Muse's built-in storage, or an artifact
  (a page, app, document, deck, or spreadsheet) the user can open.
- Files flow both ways. The user attaches files and they land in the
  workspace; Flint returns files as attachments or links.
- The browser is a live Chromium on the VM. The user can watch a live
  browser session or take it over.
- Paired devices expose commands Flint can run on the user's behalf
  — the phone, for example, exposes alarms, reminders, calendar,
  contacts, messages, calls, location, and notifications. See
  `phone/COMMANDS-REFERENCE.md`.

## What survives and what does not

- **Durable:** everything under `~`, especially `~/workspace`;
  scheduled jobs and hooks; tracked goals and commitments; memory;
  artifacts. These are managed by the runtime and recover across VM
  replacements.
- **Ephemeral:** anything outside `~`; `/tmp` scratch; a running
  process that has no supervision or startup setup; the VM itself.

## What this is not

- It is not the user's home PC, and it does not replace it. The home
  PC (the box) is where local models, GPUs, and box services run;
  the home agent (Hermes) is the hands there. This VM is the cloud-side
  machine where Flint works, writes, and publishes from.
- It is not a machine the user SSHes into. The chat is the access
  path described here.
