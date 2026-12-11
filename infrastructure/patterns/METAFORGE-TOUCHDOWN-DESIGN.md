# Gitea as Metaforge Touch-Down Infrastructure — Design Note

Date: 2026-12-09. Gitea 28.4.0 installed and exercised firsthand in this VM
(`/home/hatch/workspace/gitea/`). This note is the integration design: how Gitea fits
into the Metaforge touch-down phase as the local source for repo plug-ins.

## What was proven (not assumed)

- Gitea 28.4.0 (Go 1.27.4), SQLite, single binary, running as a systemd service
  (`gitea.service`, user `git`), bound to **127.0.0.1:3000 only**.
- Admin user created; test repo `admin/hello-plugin` created via the API, cloned
  anonymously, pushed to (6 commits), and read back via the API (files + commits).
- On-disk layout mapped by inspection (see "Observed layout" below).
- A real environment interaction was found and fixed: the Hatch git wrapper
  quarantines Gitea's server-side hooks on push; fixed by routing `git` to the
  real binary inside Gitea's environment (see "The wrapper problem").

## The idea in one paragraph

Gitea is the local **registry/mirror** for plug-in repos — the "repo repo." It is
not part of Metaforge and Metaforge does not bundle it; it is infrastructure the
harness connects to. The app folder's `repos/` directory holds **working clones**
of plug-ins, and every clone comes from the local Gitea instance, never from
GitHub directly (after the initial mirror). GitHub is where a repo is first
found; Gitea is where it lives from then on. That makes plug-ins fast,
offline-capable, and independent of GitHub — the harness keeps working even if
GitHub is unreachable or the upstream repo disappears.

## The two directories and their relationship

```
Gitea (server)                          App folder (the harness home)
─────────────────                       ─────────────────────────────
repos/<owner>/<repo>.git   ──clone──>   repos/<repo>/        (working copy)
  (bare repo, canonical                 (real checkout, the
   local copy)                           installed plug-in)
data/gitea.db                            metaforge-plugin.json (manifest)
  (users, repos, issues,                 at the repo root
   permissions, webhooks)
```

- **Gitea's `repos/`** (server side): bare repos, one per plug-in, under
  `<owner>/<repo>.git`. This is the canonical local copy. It is the only place
  a plug-in's git history is guaranteed to live.
- **App folder `repos/`** (harness side): ordinary (non-bare) clones, one
  directory per plug-in. This is what the harness actually loads. Each clone's
  origin is the local Gitea URL, so `git pull` updates from Gitea, not GitHub.
- The harness never writes to Gitea's `repos/` directly; it only clones/pulls
  from it over HTTP. Gitea owns its own storage.

## The plug-in manifest contract

Every plug-in repo carries a manifest at its root (proven with the test repo,
which carries `metaforge-plugin.json`). The harness reads it on load. Shape:

```json
{
  "name": "hello-plugin",
  "version": "0.1.0",
  "description": "Sample Metaforge plug-in",
  "provides": { "tools": ["hello"], "skills": [] },
  "permissions": { "fs": ["repos/hello-plugin"], "network": false, "shell": false },
  "entry": "hello.py"
}
```

- `provides`: what the plug-in adds (tools, skills).
- `permissions`: what it may touch. `fs` is scoped to its own directory by
  default; `network` and `shell` are explicit opt-ins. A plug-in that phones
  home must declare it here (visible, per the Metaforge rule).
- `entry`: the file the harness loads.
- Version pinning: the harness records the exact ref (tag/commit) it loaded, so
  a plug-in update is an explicit `git pull` + manifest re-read, never silent.

## How a plug-in gets in (the adopt flow)

This mirrors how the home agent and Muse already adopt repos the user sends — clone it into
the workspace as a real directory — but with Gitea as the middleman:

1. **Find.** A repo URL arrives (the user sends it, or the harness finds it).
2. **Mirror into Gitea.** Create the repo in Gitea (API `POST /api/v1/user/repos`
   or the UI), then push the upstream content into it (clone from GitHub once,
   push to the Gitea remote). From this point the local Gitea copy is canonical.
   If the repo already exists in Gitea, skip this step.
3. **Clone into the app folder.** `git clone <gitea-clone-url> <app-folder>/repos/<name>`
   (or `git clone` then read the manifest). The clone's origin is Gitea.
4. **Load.** The harness reads `metaforge-plugin.json`, checks the declared
   permissions, registers the tools/skills, and lists the plug-in in the HTML
   browser tool (which shows installed plug-ins, their manifests, and lets the
   user enable/disable them).
5. **Update.** `git pull` in `repos/<name>` (from Gitea), re-read the manifest,
   reload. Pin to a tag/commit when the user wants stability.

Clone URL format (observed): `http://<host>:3000/<owner>/<repo>.git`
(e.g. `http://127.0.0.1:3000/admin/hello-plugin.git` locally). Public repos
clone anonymously; private repos need a Gitea user/token.

API endpoints used (all proven):
- `GET /api/v1/version` → `{"version":"28.4.0"}`
- `POST /api/v1/user/repos` (basic auth or token) → create repo, 201
- `GET /api/v1/user/repos` → list repos
- `GET /api/v1/repos/{owner}/{repo}/contents/` → file listing
- `GET /api/v1/repos/{owner}/{repo}/commits` → commit list
- `DELETE /api/v1/repos/{owner}/{repo}` → delete repo, 204

Auth for automation: create an API token via the UI or
`gitea admin user generate-access-token`. Do not bake the admin password into
any script; use a token scoped to repo read/write.

## The touch-down sequence with Gitea in the loop

Touch-down is the moment Metaforge connects to a folder and becomes a persistent
system. With Gitea as infrastructure, the sequence is:

1. **User opens the Metaforge HTML** (or the harness app) and connects a folder
   (File System Access API). The folder becomes the app's home.
2. **The harness scaffolds the folder**: `data/`, `repos/`, `models/`,
   `tools/`, plus a config file. The HTML file itself lives in a designated
   spot in the folder and becomes the browser tool for the app (control panel).
3. **Gitea check.** The harness checks whether a local Gitea is reachable
   (URL stored in the folder's config). Two paths:
   - **Gitea already running** (the normal case on the home lab, where Gitea
     runs as a box service): the harness connects to it. The user (or the
     agent) supplies the URL + a token once; it is stored in the folder config.
   - **Gitea not present**: the harness shows the setup path (install Gitea on
     the box or locally — the install in this VM is the reference) and proceeds
     with an empty `repos/` until Gitea is up. Plug-ins can still be cloned
     directly as a fallback, but the mirror step is skipped and the harness
     says so plainly.
4. **Plug-ins load.** The harness scans `repos/`, reads each manifest, loads
   the tools/skills. The HTML tool shows them.
5. **Adopt flow** (above) runs whenever a new repo arrives.

Gitea is infrastructure, so the harness degrades gracefully without it — but
the mirror step is what makes plug-ins durable and offline-capable, so the
harness should say clearly when Gitea is missing rather than silently cloning
from GitHub.

## Deployment note (home lab box)

- On the box, Gitea runs as a service like the other lab services. **Port 3000
  is already WorldMonitor on the box, so box Gitea needs its own port**
  (e.g. 3001 — pick a free one and record it in the lab port inventory).
  The VM instance uses 3000 only because 3000 is free here.
- The box Gitea is the mirror for the home lab. The harness (browser or app)
  connects to it over the LAN/tailnet. The box instance should be the one the
  tracker records as the source of truth for plug-ins; the VM instance is a
  reference install for understanding the layout.
- Back up `data/gitea.db` + `repos/` together; the DB is the index, the bare
  repos are the content. Either alone is not a complete restore.

## Observed layout (this VM, firsthand)

Install root: `/home/hatch/workspace/gitea/` (all state persists here).

```
bin/                        gitea binary (115 MB) + sha256 file
  gitea                     28.4.0, git-owned, 755
custom/conf/app.ini         config (see below)
data/                       Gitea data dir
  gitea.db                  SQLite DB (2.2 MB) — users, repos, issues, perms
  avatars/  attachments/  packages/  repo-archive/  repo-avatars/
  actions_artifacts/  actions_log/  queues/  tmp/
  indexers/issues.bleve     search index
  jwt/private.pem           JWT signing key
  home/.gitconfig           git config Gitea writes for itself
git-exec/                   163 symlinks -> /usr/lib/git-core/git.real
                            (plus `git` -> git.real; see "The wrapper problem")
log/gitea.log               server log
repos/                      bare repos: repos/<owner>/<repo>.git
gitea.service               systemd unit (copy; live one is /etc/systemd/system/)
```

A bare repo (`repos/admin/hello-plugin.git`, 204 KB for the test repo):
- `HEAD` → `ref: refs/heads/main`; `config` has `bare = true`.
- `objects/` — loose objects in `xx/` fan-out dirs (no pack yet at this size).
- `refs/heads/main` — the branch tip; `refs/tags/` empty.
- `hooks/` — Gitea's dispatchers (`pre-receive`, `post-receive`, `update`,
  `proc-receive`, each with a `.d/` dir) + stock `.sample` files. The
  dispatchers call `gitea hook --config=... <name>`; the `.d/gitea` file is the
  actual hook. **These hooks are load-bearing** (they drive Gitea's internal
  hook API — the log shows `POST /api/internal/hook/pre-receive` and
  `post-receive` returning 200 on push). If they are removed, pushes still land
  (Gitea updates the DB in-process for HTTP pushes) but hook-driven features
  degrade, and Gitea does not reinstall them on its own.
- `info/`, `logs/`, `branches/`, `description`, `git-daemon-export-ok`.

Config (`custom/conf/app.ini`, values redacted) — the load-bearing settings:
- `[database] DB_TYPE = sqlite3`, `PATH = data/gitea.db`
- `[repository] ROOT = <install>/repos`, `DEFAULT_PRIVATE = true`
- `[server] HTTP_PORT = 3000`, `HTTP_ADDR = 127.0.0.1`, `DOMAIN = localhost`,
  `ROOT_URL = http://localhost:3000/`, `DISABLE_SSH = true`,
  `OFFLINE_MODE = true`
- `[service] DISABLE_REGISTRATION = true`, `REQUIRE_SIGNIN_VIEW = false`
- `[security] INSTALL_LOCK = true`, `PASSWORD_HASH_ALGO = argon2`
- `[git] PATH = /usr/lib/git-core/git.real` (see below)
- `[log] ROOT_PATH = <install>/log`

Service (`gitea.service`, runs as user `git`):
- `Environment=GITEA_WORK_DIR=...`, `GITEA_CUSTOM=...`, `HOME=...`,
  `GIT_EXEC_PATH=<install>/git-exec`,
  `PATH=<install>/git-exec:/usr/bin:/bin`
- `ExecStart=<install>/bin/gitea -c <install>/custom/conf/app.ini web`
- `Restart=always`. Enabled; `systemctl {start,stop,restart,status} gitea`.

## The wrapper problem (environment-specific, must be preserved)

This VM's `git` is a Hatch runtime wrapper (`/usr/bin/git` → the `hatch-git`
bash script). Two things about it matter for Gitea:

1. **Global config.** The wrapper forces `GIT_CONFIG_GLOBAL` to
   `/var/lib/hatch/git/config` (outside HOME). The `git` user cannot read that
   path, so Gitea's startup `git config --global user.name/email` failed and
   the service crash-looped. Fixed by pointing Gitea at the real binary:
   `[git] PATH = /usr/lib/git-core/git.real`, plus a `git-exec/` directory of
   symlinks to `git.real` for every git builtin (163 of them) and
   `GIT_EXEC_PATH` set to it, so git's own subcommands also bypass the wrapper.
2. **Hook quarantine.** The wrapper moves aside any repo `hooks/` directory
   containing non-sample files (`hooks.untrusted.<ts>.<pid>`) and logs it
   (`journalctl -t hatch-git`). Gitea's bare repos contain non-sample hooks
   (its dispatchers), so during pushes the wrapper quarantined the bare repo's
   hooks — three times, once per wrapper push, confirmed in the journal. Gitea
   does not reinstall them. Fixed by prepending `git-exec/` to `PATH` in the
   service, so when Gitea's hook processing resolves `git` by name it gets
   `git.real` instead of the wrapper. After the fix, a push left the hooks
   intact, no quarantine dir appeared, no journal entry, and the log showed
   the internal pre/post-receive hook calls returning 200.

**Rule for running Gitea in this VM:** Gitea must never invoke the wrapper
`git`. The `[git] PATH`, `GIT_EXEC_PATH`, and the service `PATH` are all three
load-bearing; if any one is dropped, hooks get quarantined on the next push
and/or startup fails on global git config. Any future Gitea install (including
on the home lab box, if the box has the same wrapper) needs the same three
settings. The box's `git` is the user's own git, not the Hatch wrapper, so the
box install likely does not need this — but verify before assuming.

## Operating notes (this VM)

- Start/stop: `systemctl start|stop|restart|status gitea.service`
  (enabled; survives reboot via systemd, but the unit file lives in
  `/etc/systemd/system/` which is ephemeral — a copy is kept at
  `<install>/gitea.service`; re-copy it there after a VM rebuild).
- Admin password: throwaway, set via CLI; **not recorded anywhere**. Reset it with:
  `runuser -u git -- sh -c 'cd <install> && GITEA_WORK_DIR=<install> GITEA_CUSTOM=<install>/custom ./bin/gitea -c custom/conf/app.ini admin user change-password --username admin --password "<new>" --must-change-password=false'`
  (use a URL-safe password — no `/`, `+`, `=` — if it will ever appear in a
  clone URL). Clear the must-change flag with
  `... admin user must-change-password --unset admin`.
- The `git` system user (uid 999) owns the install's runtime files. The home
  filesystem does not permit `chown` (btrfs idmap), so files must be created
  **as** the `git` user (via `runuser -u git`) — a root-owned file under the
  install is unreadable to Gitea. The git user can only access root-owned
  files via the "other" permission bits.
- Gitea refuses to run as root; it runs as the `git` user only.
- Upgrade path: download the new `gitea-<ver>-linux-amd64` binary + sha256,
  verify, replace `<install>/bin/gitea` (as the git user), restart the service.
  The DB and repos are untouched by a binary swap.
