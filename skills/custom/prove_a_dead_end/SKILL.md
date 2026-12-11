# Prove a dead end before you report it

## Check the version and build date first

- Read the release or changelog for the exact version on the machine before you call a failure current.

- Compare the build date on the machine with the date the fix shipped, because a build that predates the fix proves nothing about the current release.

- Re-run the research at current values when the earlier research is old, and name the version you checked in the claim.

- Treat a failure from one build as a fact about that build only, never as a fact about the project or the model.

## Try every engine or backend that could serve it

- List every engine or backend on the machine that could run the model or feature, and try each one before you stop.

- Treat a failure in one engine as a failure in that engine only, and move to the next engine instead of reporting a dead end.

- Check the other engines when the user asks for what does run it, because the question is which path works, not which path failed first.

- Name each engine you tried and the exact error each one gave, so the next reader can see what was actually tested.

## Name the mechanism, not the symptom

- State the exact error, the exact missing feature, or the exact limit that blocks the path, with the source that defines it.

- Read the system docs or source for the mechanism before you rule on what the system cannot do.

- Check the setup first when a limitation appears, because a missing observer, a wrong flag, a streamed call, or a token cap can look like a system limit.

- Label the claim UNPROVEN when the mechanism is not in the docs, the source, or an exercised test, and say what test would prove it.

## Report the claim with its proof

- Report a dead end only with the version, the engines tried, and the mechanism beside it.

- Say which part is still untested when any check is missing, instead of filling the gap with a guess.

- Correct the record in one line when new evidence overturns a claim, and name the check that overturned it.

- Run the test on the machine when a capability can be tested there, instead of passing the test to the user as a decision.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When one engine fails and the user wants the capability, research what does run it and report that path.

- When the docs are silent on a setup, test it on that setup before you present it as a pick.

- When a score or a failure looks surprising, re-check the harness and the setup before you re-check the model.