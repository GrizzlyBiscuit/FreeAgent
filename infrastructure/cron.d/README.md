# cron.d/

Scheduled work that runs while the user is away: reminders, recurring checks, and anything the user wants done at a set time or on a repeating schedule.

## Structure

One Markdown file per job, named `<job-id>__<schedule>.md`. The schedule is part of the filename:

- `daily/<id>__daily@HH:MM:SS.md` — every day at that time.
- `minutely/<id>__interval@30m.md` — every 30 minutes.
- `weekly/<id>__weekly@Day-HH:MM:SS.md` — once a week.
- `runonce/<id>__runonce@YYYY-MM-DDTHH:MM:SS.md` — exactly once.
- `_archive/` — definitions of jobs that already fired or were retired. The live job list lives in the runtime, not solely as files here.

## Definition format

```markdown
---
id: example-daily
enabled: true
mode: task
schedule:
  kind: daily
  at: 2026-01-01T09:00:00
  every: 1d
  timezone: UTC
metadata:
  created_by: user
---
Do the work. Say what to do, in the job's own words.
```

- `id` — unique name for the job.
- `enabled` — false pauses it without deleting it.
- `mode` — `task` (do work) or `heartbeat` (run a checklist).
- `schedule.kind` — `daily`, `interval`, `weekly`, or `runonce`.
- The body is the job's instructions, written as if to the agent that will run it.

## Example

`daily/example-daily__daily@09:00:00.md` is a minimal working example. Copy it, rename the `id`, set the schedule, and write the body for your job.

## Rules

- Scope every job to what the user approved. A yes to a one-time task authorizes exactly one runonce job. Making it recur needs its own approval that names the schedule.
- Time-boxed waits get their own runonce checks at expiry minus 60, 30, and 15 minutes; do not rely on an hourly pipeline for urgent expiry handling.
- A job that sends a message or takes an outward action needs the user's explicit approval for that action, in the job's own instructions.
