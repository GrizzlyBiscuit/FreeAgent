# Fit a model with weights plus KV cache

## Read the GGUF metadata first

- Read layers, KV heads, head dimension, and KV dtype from the GGUF metadata before you make any fit claim.

- Use the file size on disk as the weights figure, and name the quant and the file you measured.

- Read the context sizes the model actually serves on each lane, and use those contexts in the calculation.

- Treat a fit claim without metadata as a guess, and label it that way until the metadata is read.

## Compute the KV cache at the served context

- Compute KV bytes as two for K and V times layers times KV heads times head dimension times context tokens times bytes per KV element.

- Take bytes per KV element from the metadata or the runtime, and never assume a value.

- Compute the cache at every served context and at 4K, 8K, and 32K, so the fit is visible at each size the user might run.

- Recompute the cache when the context, the quant, or the lane changes, because an old total does not carry over.

## Add weights, KV, and overhead, then compare

- Add weights plus KV cache plus runtime overhead to get the total, and compare that total with the usable VRAM ceiling.

- Use 92 percent of the VRAM pool as the ceiling, and keep margin below it before you call a fit good.

- Name the pool you used, such as one card or two cards, and name the total for each candidate quant.

- Call a fit bad when the total clears the ceiling at the served context, and say which part pushes it over.

## Report the fit with its numbers

- Report weights, KV cache, overhead, total, ceiling, and context beside every fit claim.

- Present quant upgrades as a menu of options, never as a deletion list, because a bigger quant does not replace the model already in use.

- Check whether a better quant fits on one card before you settle for a smaller one, because download speed is not a quality choice.

- Say which quant you would pick and why, with the numbers that support the pick.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a model fits only with a smaller context, report the largest context that fits instead of calling the model unusable.

- When two cards can split the model, compute the split fit with the same weights plus KV plus overhead rule.

- When the KV recompute is still running, report the fit as pending instead of publishing a weights only number.