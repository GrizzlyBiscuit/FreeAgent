# Gitea restart notes (Flint VM)

> **Note on names:** "Flint" is a placeholder name from the original kit, an interchangeable variable, not a requirement. Swap in whatever agent name, persona, or model you use.

Gitea is installed at `~/workspace/gitea/` (files persist across VM replacements).
It is NOT running by default after a replacement. The runtime user and the
bind mount below do not survive one.

## Why the bind mount
`/home/hatch` is `drwxrws--- root:nogroup` on an overlay mount, and the `git`
user cannot traverse it even when added to `nogroup` (verified Dec 10:
group perms work on tmpfs but not on this overlay path). Gitea runs as the
dedicated `git` user (it refuses root), so it cannot reach its own files
under `/home/hatch`. The fix is a bind mount at `/opt/gitea`, which the
`git` user can traverse. `app.ini` points at `/opt/gitea` paths;
the home-paths version is backed up at `custom/conf/app.ini.home-paths.bak`.

## Restart after a VM replacement (one exec call — mounts are per-call namespaces)
The mount only lives while the Gitea process holds its namespace, so the
mount and the start must happen in the SAME exec invocation, with Gitea
in the foreground (it backgrounds after yield_ms and keeps the namespace).

```bash
sudo useradd -r -s /usr/sbin/nologin git   # only if `id git` fails
mkdir -p /opt/gitea && sudo mount --bind /home/hatch/workspace/gitea /opt/gitea && sudo -u git env GITEA_WORK_DIR=/opt/gitea GITEA_CUSTOM=/opt/gitea/custom HOME=/opt/gitea GIT_EXEC_PATH=/opt/gitea/git-exec PATH=/opt/gitea/git-exec:/usr/bin:/bin /opt/gitea/bin/gitea -c /opt/gitea/custom/conf/app.ini web
```

## Verify
`curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3000/` → 200.
Test repo: `admin/hello-plugin` (created Dec 9). Admin user `admin`.

## Known quirks
- `chown` does not work on this filesystem (Operation not permitted, even as
  root). Files created Dec 9 are already owned by uid 999, which matches the
  recreated `git` user, so no chown is needed.
- Do NOT run Gitea as root (it refuses) and do NOT run it as the agent user
  (the agent runs as root in this VM).
- Version: binary reports 28.4.0 (go1.27.4). Do not assert this as a real
  Gitea release series without verification — the build-plan audit flagged it.
