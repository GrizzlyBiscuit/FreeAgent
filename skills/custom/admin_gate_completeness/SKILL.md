# Gate admin pages completely

## Gate the destination on the server

- Return 404 for anonymous visitors from the server worker for the gated page and every file under it, including feeds and linked documents.

- Treat hiding a link as no gating at all, because a known address still opens the page.

- Apply the same server gate to the hub and to each child page, because gating only the hub leaves the children open.

## Hide every entry point

- Remove the tab, rail link, sidebar entry, prose link, and search index entry for a gated page when the visitor has no admin session.

- Remove the whole card or container when the link is the card itself, because unwrapping the anchor leaves loose text and an empty box that still names the gated page.

- Check the homepage, the reports page, and any other page that lists the gated page, because one leftover entry point is the leak.

- Keep the entry point visible only when the session proves admin, and test both states after each change.

## Verify as a logged-out visitor

- Open the gated page as a logged-out visitor and confirm it returns 404 before you report it gated.

- Open the homepage and the reports page as a logged-out visitor and confirm no tab or link to the gated page appears.

- Confirm no orphaned card text or empty card box remains on the homepage or the reports page for a logged-out visitor, because a page with no link can still leak the gated page through leftover text.

- Report a page gated only after both checks pass, and name the deployment id and the pages you checked.

## Available connectors

- [Cloudflare](~/workspace/custom-connectors/custom.cloudflare/CONNECTOR.md) for the worker gate and the Pages deploy helper.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Gate a page that must stay public in part by splitting the public part from the admin part, so the public part stays open and the admin part stays gated.

- When a gated page is linked from many places, fix the worker gate first, because the gate protects the page even while a leftover link is being found.
