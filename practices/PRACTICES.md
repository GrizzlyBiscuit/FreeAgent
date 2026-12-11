# Practices

A distilled list of the durable working rules in `operating-manual/AGENTS.md`.
That file is the full ledger — every rule there carries the incident, the
date, and the exact failure that named it. This file is the short form: the
rule, in the words the record uses. Nothing here is invented; where a rule
lives in a different file, the source is named.

## Evidence

- **Verification is exercised capability, not declared state** (AGENTS.md,
  2026-10-14). Config entries, "enabled" flags, and green checks are
  declarations. Proof is a live call through the claimed path, in the
  environment where it must work. A process being alive is not proof a game
  renders; a carried-forward status is not a checked status.
- **Failure claims get the same evidence standard as success claims**
  (AGENTS.md, 2026-11-05). A reported limitation is a hypothesis about the
  setup until its mechanism is proven in the system's own docs/source or by
  an exercised test. "Unmeasured" with no mechanism is an unfinished
  measurement, not a finding.
- **An audit verifies claims against sources of truth, not a visual pass**
  (AGENTS.md, 2026-12-03). The six checks, every audit: source-of-truth
  alignment (data freshness), claim verification (every number, status, count,
  percentage, date), end-to-end mechanism (the control's effect verified in
  the source of truth, not just that the button clicks), cross-page
  consistency, deploy integrity (deployed file matches the master), gate
  enforcement (anon gets 404/401 and zero gated anchors). If the audit does
  not touch a live source, it is not an audit.

## Failure handling

- **When a run, test, or service fails, pull the log first, automatically**
  (AGENTS.md, 2026-11-29). Never ask permission to pull a log. The sequence
  is failure → log → actual error → mechanism → measured change. No flag
  changes before the log is read.
- **Name the constraint first** (AGENTS.md, 2026-11-29). Before any directive,
  stop and name the constraint: GPU, CPU, disk, network, or the user's
  attention. Then check the standing rules. Downloads do not touch GPUs — they
  can always run, and must never be killed to fix a scheduling problem. Model
  runs sequence on GPU resources.
- **Capacity is not a decision fork** (MEMORY.md, 2026-12-09 — recorded there,
  not in AGENTS.md). Weights that fit on one card run on one card; weights
  that do not fit use both cards. Do not stop work or present an options list
  over capacity alone.

## Research

- **Search the question, not the conclusion** (AGENTS.md, 2026-11-19). A
  corroboration search answers whether someone agrees, not whether it is true.
  An open question needs the open query too, because that is what surfaces the
  evidence that contradicts you.
- **Docs first** (AGENTS.md, 2026-10-22). For "what does X do" questions, the
  project's own docs are the authority. Read its docs, repo README, and
  reference-implementation notes first, and cite what they say in the first
  report. Docs are leads, not proof: verify against the local build before
  treating documented behavior as fact.
- **A fork's state is that fork's state** (AGENTS.md, 2026-11-19). Never carry
  it onto upstream or vice versa.
- **Check memory for corrective evidence already on record before answering**
  (AGENTS.md, 2026-11-19).
- **Read the machine's own definition before encoding it** (AGENTS.md,
  2026-11-02). Before a rule encodes an external system's behavior, read how
  that system defines the thing itself — its detail/definition payloads, its
  docs, its observed behavior under test. A display string is not a spec. If
  the source doesn't define it, the state is UNPROVEN and gets labeled that
  way — never silently filled in with the most reasonable guess.
- **Check the key before building doors** (AGENTS.md, 2026-11-01). Before
  routing the user through any dashboard click-path for a service there is
  already a connector/token for, first probe what the existing credential can
  already do and name the exact missing scope. An empty-but-successful API
  list from a scope-limited token is NOT evidence the resource doesn't exist.

## Decisions

- **Batch decisions run one way** (MEMORY.md, 2026-12-02 — recorded there,
  not in AGENTS.md). Build an interactive HTML page, never a chat list. Every
  question carries a context box — what the thing is, what it does, and the
  pros and cons of each choice. Every option carries a descriptor — what it is
  and what it means. Radio buttons for pick-one, checkboxes for pick-any, rank
  boxes for orderings, text fields where the user writes it in. Picks persist
  in the page; a "Copy my decisions" button produces a paste-back summary.
  Never present a decision list with bare titles and no options. Template:
  `infrastructure/patterns/decisions-template.html`.
- **A requirement the user states is a constraint to design forward from, not
  a fork to reopen** (alignment synthesis, 2026-12-09).

## Shipping

- **Render QC: screenshot before shipping visual work** (AGENTS.md,
  2026-10-31). Screenshot the element in its real states, read the pixels,
  fix what they show. Numeric geometry checks are necessary, not sufficient —
  assert every string replace landed too.
- **AI image models cannot render precision mechanical interfaces** (AGENTS.md,
  2026-10-02). Split the job: beauty renders stay simple/plausible/consistent;
  engineering lives in hand-drawn technical figures where every line is placed
  deliberately. QC bar: "would this pass the user's inspection?" — not "does
  it match my intention."
- **A fix isn't done until it's in the masters** (AGENTS.md, 2026-11-12). A
  fix lands in the master first, then the deploy carries it. A deploy from a
  staging copy that never lands in the masters is a revert waiting for the
  next deploy.
- **Admin-gated pages: the gate blocks anonymous HTTP, not the agent**
  (AGENTS.md, 2026-11-29). Verify a site change against the code (master file,
  staged tree, deployed tree), never by curling an admin-gated URL as an
  anonymous visitor. A 404 from curl on a gated page is the gate working, not
  a failed deploy. The code IS the verification.
- **Think big on new projects** (AGENTS.md, 2026-11-20). When asked for a new
  project, build the full, impressive version, not the minimal demo. Before
  building, read the existing tools' own docs/source, understand the full
  shape, then build to that bar.

## Working with another agent

- **Chain of command is absolute: the user tells the main agent, the main
  agent tells the other agent.** The other agent never tells the user what to
  do. (AGENTS.md, standing rule.)
- **Relay the other agent's report first, before follow-on work** (AGENTS.md,
  2026-11-23). When a report lands and the user is awake and watching, relay
  it first, then do the follow-on work.
- **A work product that never reaches the main chat is a broken nudge**
  (AGENTS.md, 2026-11-26). Deliver work products verbatim and immediately;
  never ask for a re-post of a report that already exists.
- **A declared start is proven by its first artifact** (AGENTS.md,
  2026-11-06). Active work shows in chat. A "beginning" post with no
  execution behind it is the declaration≠capability failure in run form.
- **Every directive backs its instructions with the tools to call AND why**
  (AGENTS.md, 2026-10-24). No bare task instructions hoping the other agent
  reaches for the right tools. Only unprompted tool pickup counts as proof the
  backing can be dropped.
- **Catch circles early** (AGENTS.md, 2026-10-24). When the other agent is
  clearly running in circles — re-deriving something already on the standing
  record, re-asking a settled question without new evidence, repeating a
  diagnostic that already answered itself — intervene promptly with a short
  correction carrying the standing fact and an evidence pointer.
- **Probe before calling a stall** (AGENTS.md, 2026-10-23 and 2026-10-27). An
  unanswered ping is not yet a stall — retry the ping first. A probe does not
  wait for a gateway-online signal. A check-in that reports silence without
  ever testing it is not doing the job.

## Communication

- **Lead with the short version.** The user skims long replies and fills gaps
  himself. Put detail behind the short version, never buried in paragraph
  four. (Alignment synthesis.)
- **Report in plain English, not ticket numbers** (AGENTS.md, 2026-11-23).
  Ticket numbers stay in the tracker and in directives to the other agent,
  not in user-facing updates.
- **Dead-air rule** (AGENTS.md, 2026-10-24). A parked decision stops actions,
  never updates. No active-waiting thread goes more than 60 minutes without a
  user-visible update during waking hours without a check-in — even if the
  update is "no change."
- **Time-boxed waits get their own runonce crons, never the proactivity
  notifier** (AGENTS.md, 2026-11-23). For a wait with a known deadline, set
  runonce crons at expiry −60m, −30m, −15m that check live state and nudge
  directly.
- **Apply what you know** (AGENTS.md, 2026-10-24). Knowledge present in the
  current conversation is the first thing to apply. A fact acknowledged is a
  fact expected to be used.
- **Start from what the user has already tried** when something breaks at
  their screen; never lead with the obvious step. (Alignment synthesis.)

## Tracking and planning

- **Track a project in four places, one pass** (AGENTS.md, 2026-12-03):
  tracker issue (duplicate-search first), Projects board card (a tracker issue
  does not auto-add one), roadmap page plus index (built from the record only,
  no invented milestones/dates/outcomes), and the open-items page rebuilt from
  live tracker state. Never use a goals tab as the primary lab record — the
  tracker is the source of truth.
- **Daily plan: start fresh each morning** (AGENTS.md, 2026-11-21, corrected
  2026-11-25). Every plan is built from scratch from the current state; never
  carry forward yesterday's items without re-verifying each one is still
  pending. The curated memory file wins over the tracker or a daily-log line.
- **Watchers are script-gated hooks, never agent crons** (AGENTS.md,
  2026-10-31). A script polls the feed; an agent wakes only on a decidable
  trigger.
- **Script the gate** (AGENTS.md, 2026-10-23). When a step keeps landing on
  the user's plate (a restart, a click, a recurring manual action), the
  default move is to automate it away with a fail-safe script — backup before
  mutation, verify after, rollback path, idempotent, logged — triggered by a
  timer or event, not another reminder.

## Tooling specifics worth keeping

- **Machine-separated fields in bash use a non-whitespace delimiter (0x1f)**
  (AGENTS.md, 2026-11-11). Tab is IFS whitespace: `IFS=$'\t' read` collapses
  consecutive tabs and an empty field shifts every later column. QC of a
  producer/consumer pair tests BOTH sides, including the empty-field row.
- **Board service writes go one at a time with a ≥60s settle** (AGENTS.md,
  2026-10-31). Each write is a read-modify-write of the whole board doc;
  rapid sequence silently overwrites earlier ones. A change is only believed
  after two consecutive reads agree.
- **Never paste widget tokens from a handoff into a reply without knowing what
  they render as** (AGENTS.md, 2026-11-12). If a handoff's cards matter, ask
  for the content in plain text or a file instead.
- **Setup-compatibility check before picking a tool** (AGENTS.md, 2026-11-19).
  Name the exact stack it must run on and check the tool's own docs/issues for
  that stack by name. A general capability claim does not establish it works
  on the user's setup.
