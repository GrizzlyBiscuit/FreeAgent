# Debug an on-device wake word and microphone

## Confirm the decision record before you touch training data

- Check the current wake word in the decision record before you record or train, and use only that word.

- Check where the training clips came from, which microphone recorded them, and how many segments exist, before you retrain.

- Treat training clips from a different microphone or signal chain as a mismatch, and collect fresh clips from the device microphone instead of retraining on the old set.

- Record the microphone, the clip count, and the wake word with every training run, so a later session can check provenance without guessing.

## Match live input to what the model trained on

- Compare the numeric range and scale of the live audio features with the range the model trained on, before you blame the model.

- Convert raw samples into the training range, such as dividing int16 samples by 32768 for a model trained on negative 1 to 1, and verify the conversion with a known loud input and a known quiet input.

- Check the channel slot and the sample rate against the training setup, because a wrong slot can read silence while the microphone works.

- Run a live monitor and read the raw values first, and treat a constant score near 1 or near 0 across very different inputs as a scaling or saturation fault, not as a working detector.

## Change the variable after repeated identical results

- Run a diagnostic at most twice with the same setup, and change one variable on the next attempt instead of repeating the identical test.

- Swap in a known good microphone after repeated all-zero reads, because a dead microphone returns the same zeros no matter how many times you test it.

- Test each hypothesis with a different setup, such as a different slot, a different channel, or a direct wire, and record what each test ruled out.

- Stop chasing software causes once a hardware swap produces live nonzero values, and name the dead part in the record.

## Prove the output path before you judge sound

- Check that the amplifier and speaker pins are present in the firmware build before you test for sound, because a missing output path cannot produce a beep.

- Treat a trigger firing as proof of detection only, and treat audible sound as unproven until the user hears it or a microphone captures it.

- Test the tone at a low gain first, then raise it in steps, and record the gain that produced each result.

- Treat sound that changes with wire position as a wiring or amplifier fault, and swap one component at a time while you record each result.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Collect training clips on the device microphone from the start, so training and deployment share one signal chain.

- Keep a small set of held-out device recordings, and score every retrained model on those before flashing.

- Record a short known phrase and a silence sample on the device, and use them as the first check after every firmware change.