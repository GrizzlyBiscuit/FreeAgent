# Audit a page against its source of truth

## Name the source of truth first

- Identify the live source for every claim on the page before you open the page, such as the tracker for an issue list or the API for a feed.

- Fetch the live page and the live source in the same audit, because a page checked against a stale copy can still disagree with the truth.

## Diff the data and confirm the effect

- Compare every count, status, date, and listed item on the page with the same value in the live source, and record both values side by side.

- Report drift as a finding even when the page renders perfectly, such as issues closed in the tracker that the page still lists as open.

- Follow verify_rendered_affordances for the rendered control check, then click each promised control and check the live source for the effect it promised.

- Follow gitr3kt_pages_deploy for deploy integrity and admin_gate_completeness for gate enforcement, and confirm an anonymous visitor gets 404 or 401 on a gated page.

## Report findings with their evidence

- Run the audit as a scripted and repeatable diff, not as ad hoc clicking, so a later run can repeat the same checks.

- Give each finding a severity and the evidence beside it, with the source value and the page value and the actual numbers.

- Call a page a pass only when it matches its live source on every checked claim, and name the source you diffed.

## Available connectors

- GitHub connector for reading live tracker issues, counts, and statuses to diff against a page.

- Cloudflare connector for the Pages deploy helper and the worker gate when you check deploy integrity and gate enforcement.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Rebuild a static snapshot page from live tracker state before you audit it, because auditing a known stale snapshot only restates its staleness.

- Audit the site against the tracker as a whole when a project is missing, because a search that returns zero issues for a live project is itself a finding.
