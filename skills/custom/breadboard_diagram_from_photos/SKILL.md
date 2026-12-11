# Build a breadboard wiring diagram from photos

## Transcribe the hardware before you draw

- Read the user's photos of the board and each module before you draw anything, and build a pin table with side, row and label for every pin.

- Count the pins on each side from the photo and record the first and last labels on each side, because a miscount shifts every pin that follows.

- Measure rail starts, pin spacing and module footprints from the photos and the user's measurements, and never assume standard breadboard geometry.

- Ask the user to confirm any placement you could not measure cleanly, and label it unconfirmed in the diagram instead of guessing.

## Draw from the table, not from memory

- Place every pin, wire and rail from the pin table, and check each wire endpoint lands on a hole that physically exists.

- Keep the rail start rows in the drawing identical to the physical board, and check the first rail hole before you place any rail connection.

- Remove stale labels such as arrival badges when the fact behind them changes, and check the whole diagram for resurrected labels after every edit.

## Check the rendered diagram against the photo

- Render the diagram to an image and read the image yourself before you report anything about it.

- Compare each pin label, wire endpoint and rail start in the rendered image against the source photo, one by one.

- Report the diagram as verified only after that pixel check passes, and name what you checked when you report it.

- Own a misread in one line when the user corrects it, fix the pin table first, then redraw from the corrected table.

## Keep a regression list across revisions

- Keep a written list of every defect the user has already corrected, with the exact row, pin or label it touched.

- Re-check every item on that list after each regeneration or edit, because a fresh render can bring back a fixed defect.

- Edit the diagram generator constraints when a defect recurs, so the next render cannot repeat it.

- Present the new version with the regression list results, and say which items passed and which are still open.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Photograph each side of the board straight on with a ruler in frame, so pin rows and spacing can be read without perspective guesswork.

- Build the diagram in small stages with one module wired at a time, and get the user's eyes on each stage before you add the next module.

- When a placement is uncertain, offer the two most plausible placements and let the user pick, instead of presenting one guess as settled.
