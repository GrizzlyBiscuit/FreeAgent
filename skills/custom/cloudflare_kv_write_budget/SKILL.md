# Budget Cloudflare KV writes for polling loops

## Budget the writes before you build the loop

- Work out writes per day as 86400 divided by the write interval in seconds before you build any loop that writes to KV.

- Compare that number with the 1000 free writes per day on the Workers free plan and keep the total under the limit with room to spare.

- Count every writer that shares the store, because board moves and purchases and spell grants and coupon syncs all draw from the same daily budget.

- Treat a 21 second heartbeat as a budget failure on its own, because it writes about 4100 times a day and burns the 1000 write budget in about 5.8 hours.

## Split fast reads from slow writes

- Poll state with a read-only GET at the fast cadence the user needs, because reads carry a far larger daily limit than writes.

- Keep state writes on a slow cadence, such as an hourly heartbeat that costs only 24 writes a day.

- Check a 20 second GET order poll against the read limit the same way, because 4320 reads a day is about 4 percent of the 100000 reads per day limit.

- Never let a fast poll write anything, because a poll that writes turns a liveness check into a budget drain.

## Keep bookkeeping writes out of the critical path

- Make guard resets and counters and other bookkeeping writes non-blocking, so a failed write never turns a good sign-in into a 500 error.

- Prefer a stateless signed session that needs no write at all over a session that must record each login.

- Stop retrying writes once the budget is exhausted, because repeated puts land nothing and only add failed attempts to the log.

- Fail open on reads while writes are blocked, and say plainly that writes are paused until the daily reset instead of reporting a generic error.

## Make the cadence configurable and visible

- Expose the poll interval and the heartbeat interval as settings the user can change, so a tight budget can be fixed without a code change.

- Show the current budget use and the reset time on the status page, so the next burn is visible before it blocks writes.

- Alert at 50 percent and again at 90 percent of the daily write budget, because the overnight burn passed both marks hours before it hit the limit.

## Count atomically under load

- Never count a rate limit or a counter with a KV read followed by a KV write, because two concurrent readers can read the same value and one write then overwrites the other.

- Use a Durable Object atomic counter for a counter or a rate limit that concurrent requests can hit, because the object serializes updates and the count survives a burst.

- Keep the proven failure in mind. A 70-publish burst counted only 6 under a KV read-modify-write, and the same burst counted correctly after the counter moved into the Durable Object.

- Treat a KV read-modify-write limiter as unproven under load until a burst test proves it, and name it unproven in the deliverable when no burst test has run.

- Check the Grimoire chat limiter first when you touch a KV limiter, because it still uses the same read-modify-write pattern and is unproven under load.

## Available connectors

- [Cloudflare](~/workspace/custom-connectors/custom.cloudflare/CONNECTOR.md) for the Workers and Pages API and the board write helper.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Batch state changes into one write per interval instead of one write per event, when the reader can tolerate slightly stale state.

- Move a hot counter out of KV into memory on the polling host when only that host reads it, and write the durable value on the slow cadence.
