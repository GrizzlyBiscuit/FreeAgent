# Verify every promised control in the rendered page

## Enumerate the states first

- Before testing, list every state the flow can be in — every question, every branch, every confirmation, every done state. For an onboarding flow that is name, want, life (each question it can ask), summary, confirm, done.

- A flow is not a pass until every state was driven, not just rendered. The load state is one state, not the flow. A bug that lives three steps deep (a Skip button promised in the third question) is invisible to a check that only ever sees the first screen.

- A control promised in state N gets tested in state N. If the copy in state N says "tap Skip", the Skip control must render and work in state N — it does not count that a Skip control exists somewhere else in the flow.

## List every control the copy promises

- Read the page copy and list every control it promises, such as a Skip button, a Next button, a link, or a form field.

- Treat a word that names an action as a promise, even when the word sits in small text or after an or.

- Keep the list beside the page while you test, and test every item on it before you call the flow a pass.

## Check it in the rendered page

- Open the served page at the width the user will use, and look at the rendered page rather than the source alone.

- Find each promised control in the rendered pixels and confirm it is visible, enabled, and labeled the way the copy says.

- Treat a control that exists in the source but does not render as missing, because the user cannot tap source code.

- For a flow change, walk the flow step by step with a headless driver — the driver is the default, not the exception. The pattern from the life-skip fix (2026-11-27): a local HTTP server plus a driver page that loads the flow in an iframe and drives it, answering each question and advancing each step, screenshotting and asserting at each state. A static read of the source cannot catch two things that are never on screen together.

- Test the flow over the same origin the user opens, because a copy served from a different origin can lose a cached model or a saved state.

## Click it and prove the effect

- Click each promised control in the rendered page and watch the state change it should cause.

- Confirm a Skip control actually skips, a Next control actually advances, and a link actually opens its target.

- Treat a click with no effect as a failure, and say which control failed and what you expected to see.

## Test with drifted phrasing

- Test the flow with answers that drift from the exact wording you used to build it, because a test that repeats your own phrasing proves only that case.

- Try a short answer, a long answer, and an answer in different words for each question the flow asks.

- Keep a control that only works for one exact phrase as a failure, and fix the flow before you call it a pass.

## Report only what the rendered check showed

- Name each promised control and the rendered check it passed or failed before you report a result.

- Report a flow as a pass only when every promised control rendered and worked, and name any control you could not test.

- Name the states you drove, not just the widths — a later reader should be able to see which states were exercised and which were not.

- Say which width and which origin you tested, so a later reader can repeat the check.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check the flow on a phone width as well as a desktop width when the user will open it on a phone, because a control can render on one width and vanish on the other.

- Ask the user to tap a control only when their tap is the one proof that can settle it, and report the result from their tap rather than from the test alone.
