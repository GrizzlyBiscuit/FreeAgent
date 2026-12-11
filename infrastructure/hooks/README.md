# hooks/

Event-driven automations: scripts that watch for an event and fire the moment it arrives (as opposed to cron, which fires on the clock).

## Structure

- `definitions/` — one JSON file per hook. Each definition names the script to run, how often to poll, and what to do with what it finds.
- `scripts/` — the watcher scripts themselves (kept outside this repo unless they are generic).

## Definition format

```json
{
  "version": 1,
  "id": "example-watch",
  "enabled": true,
  "script_path": "~/hooks/scripts/example-watch.sh",
  "prompt": "What the worker should do when new events arrive.",
  "poll_interval_secs": 300,
  "script_timeout_secs": 600,
  "delivery": { "surface": "main" },
  "presentation_locale": "en-US",
  "created_at_ms": 0,
  "updated_at_ms": 0
}
```

- `id` — unique name for the hook.
- `enabled` — false pauses it without deleting it.
- `script_path` — the watcher script. It should print new events (or nothing) and exit; the hook delivers what it prints.
- `prompt` — instructions for the worker that handles the events.
- `poll_interval_secs` — how often the watcher runs.
- `script_timeout_secs` — kill the watcher if it runs longer than this.
- `delivery.surface` — where the result lands (`main` = the main chat).

## Example

`definitions/example-watch.json` is a minimal working example. Copy it, rename the `id`, point `script_path` at your own watcher, and rewrite the `prompt` for your event.

## Rules

- A hook never contacts anyone outside the home lab and never uses the user's private information on a public platform without the user's explicit approval.
- Delivery is the hook's job: a work product that never reaches the main chat is a broken nudge, not a quiet channel.
- Keep secrets out of hook definitions. A webhook URL or token lives in a 600-perm file the script reads, never in the JSON.
