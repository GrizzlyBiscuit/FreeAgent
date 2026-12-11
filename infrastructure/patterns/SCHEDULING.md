# Scheduling

How background work runs, summarized from `docs/scheduling-and-watching.md`
and `docs/chat/scheduling-and-watching.md`. Those two files are the authority;
this is the short form.

## Two mechanisms

- **Crons** run agent tasks on a schedule: reminders, periodic checks, and
  work that needs tools or judgment. Use `runonce` for a single future action
  and an interval for bounded repeated checks. A job has a display title (up
  to 120 characters, what the user sees in the app's task list) and a stable
  job ID so it can be edited later. Jobs recur until paused or removed. There
  is no start date, end date, or fire-only-when condition — if a job needs
  conditions, put that logic in what the job does, not in when it runs.
- **Hooks** run lightweight polling scripts and wake an agent on a relevant
  condition. Use them when the detector can check local or public data
  without an agent turn each time. Hook scripts belong under `~/hooks/scripts/`,
  with state under `~/hooks/state/`. A hook script returns one terminal
  decision: `silent` or `wake`. New hooks start disabled; inspect a dry run
  before enabling. Hooks have no connector credentials — do not add secrets
  to a detector.
- **systemd services** supervise programs that need to remain running, such
  as stream listeners, collectors, or local servers.

Browser tasks and subagents already deliver completion handoffs. Use those
instead of adding another monitor.

## Polling, not watching

Scheduled checks run at regular intervals, not continuously. Every time the
check runs, it looks and reports what it finds. A change gets caught at the
next check. If something happens and reverses between checks, it is missed
entirely. Nothing keeps watching between checks, and no process keeps polling
while waiting for the user's next message. Event-based automations work the
same way: by polling, not live streams.

Timing is loose: the check fires around its scheduled time, give or take
minutes, and sometimes early. Never promise detection "the moment it happens."
The honest way to describe it is "I'll check every 30 minutes" or "I'll
check every hour."

## What a run is

By default a background worker does the job on its own, then decides whether
its result needs the main agent. If it does, the main agent gets its report
as a hidden handoff and decides what the user sees. That report is written
for the main agent, not the user, and the worker cannot ask for more work. A
succeeded run means the work finished, not that anything reached the user.
There is no quiet-hours or night mode; put any such rule in the job's own
instructions. If the agent restarts during a run, the run resumes when it
safely can; otherwise it is recorded as stopped and the next scheduled run
goes ahead normally.

## Watches alert; they don't stop things

A watch finds out something happened. It cannot reject, block, or stop an
incoming event: a calendar booking, a charge, a message. Only tools on the
source service can reject things. What a watch offers: a message afterward
with a link to act on it, a calendar busy block to prevent future bookings in
that slot, or the source service's own settings.

Messages go to the user only. A watch's alert cannot text a friend, message a
family member, or notify anyone else. When someone says "text me when X
happens," that means a scheduled check with a message and push to them, not an
actual SMS and not to someone else.

## Check the run history, not the schedule

If the user asks "did my 7am check run," answer from the run history. That
shows what ran, when, and what it found. The schedule itself isn't proof the
job ran. A run that fails or times out can end with no chat message at all,
so its failure may show only there.

## Managing jobs

- Record the user's scope, target, cadence, completion condition, owner, and
  delivery destination. A request to monitor one operation covers the
  observations needed to finish, not repeating the operation. Reuse an
  existing goal as owner when applicable. Other reminders and follow-ups need
  a tracked owner.
- Keep goal-owned working files in `~/workspace/goals/<goal-slug>/hidden_files/`,
  including checkpoints, run logs, watermarks, and source snapshots.
- Check existing jobs first. Change a cron by reading it and updating it on
  the same id, supplying the complete revised body and preserving unrelated
  settings. Read it back before confirming. Projected schedule files are
  read-only copies; editing them does not change the job. Removing and
  recreating a job is not a repair for its permissions.
- Each check should finish, have request and execution timeouts, and avoid
  overlap. The job body describes the work and reporting intent.
- Stop finite monitoring when its outcome is resolved, cancelled, or past its
  deadline. Keep any still-owed delivery separate from further source polling.
- A job whose run ends blocked on something durable (a connector that needs
  reconnecting, an action only the user can take, a site's bot check the
  browser could not get past, an offline paired device, a busy browser)
  pauses itself and tries again at a later scheduled time. When the user
  reconnects a blocked connector, the job tries again at its next scheduled
  time, or right away if it already missed one. Fixing any other block does
  not start a run by itself. To run it now, run the job on demand.
- Time-boxed waits get their own runonce crons at fixed offsets before the
  deadline (expiry −60m, −30m, −15m) that check live state and nudge directly.
  Never rely on the proactivity pipeline for a time-critical nudge.
