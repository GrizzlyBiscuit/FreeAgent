# Validate the bench harness before trusting the scores

## Prove every flag changes behavior

- Run one tiny case with the flag on and with it off, then compare the outputs before you trust the flag.

- Read the tool docs or source for the exact flag spelling, because a plausible flag can be silently ignored.

- Treat a flag that changes nothing in the pilot as a defect, not a setting. On 2026-11-25 the gpt-oss reasoning flag was a hint the model ignores, while `--reasoning-budget 0` was the knob that worked.

- Record the exact flag string that the pilot proved, and use that string in the full run.

## Calibrate the grader on known answers

- Feed the grader a known correct answer and a known wrong answer, and confirm it scores both as expected.

- Make the grader detect the function the model actually defined instead of hard coding one expected name.

- Treat a hard coded name as a defect, because it turns correct code into a NameError and understates every score.

- Re-run the grader after any rename or format change, and treat old scores as stale until the new grader confirms them.

## Check the parser and the expected values by hand

- Compute each expected value independently, by hand or with a separate calculation, before you trust the set.

- Test the parser on a case where the question restates a different number from the answer, and confirm it reads the answer.

- Fix the test set first when the parser and the expected value disagree, and mark the affected column provisional until the fix is verified.

## Pilot one model before the full matrix

- Run one model end to end through the full pipeline before you run the matrix, and read its raw outputs.

- Fix the harness when the pilot fails, then re-run the pilot, because a harness change invalidates every score taken before it.

- Publish a ranking only after the pilot passes, and label any column that still depends on an unfixed parser or grader as provisional.

## Report scores with their harness state

- Report the flag string, the grader version, and the parser version beside the scores, so a later reader can tell what produced them.

- Name the models, the context size, and the backend for each run, and keep those settings identical across the matrix.

- Say which fix moved a score when it changes after a harness fix, and keep the old number visible as superseded.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split one model family into its own pilot when the harness keeps failing on that family, and keep the main matrix on the proven path.

- Run the pilot on the smallest model and the hardest question when time is short, because that pair exposes flag, grader, and parser defects fastest.

- Re-check the harness before you re-check the model when a score looks surprising, because three successive surprises in one day were all harness defects.
