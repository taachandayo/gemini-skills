# Iterative Build Regression Guard

## Carry a fix list forward

- Start a fix list for the project at the first user-reported defect and keep it in the project folder, with one line per defect, the build that fixed it and how it was checked.

- Add every new defect and every user correction to the list before editing, including defects you found yourself.

- Treat the list as part of the deliverable, so a later session or a rebuild from a different starting file picks it up instead of relying on chat memory.

## Recheck before each delivery

- Recheck every item on the fix list against the new build before you present it, not only the item you just changed.

- Check controls in every state they appear in, such as paused, stopped, empty and populated, because a control restored in one state can still be missing in another.

- Check that data the user creates is actually persisted, including attached files or audio, and read back what was saved instead of trusting the save action.

- Stop the delivery when any earlier fix fails its recheck, fix that regression first and say plainly that it was a regression.

## Separate what you can verify from what you cannot

- Label each fix list item as verified in this environment, verified by a build or packaging check, or still needing a real device test.

- Name the features this environment cannot exercise, such as microphone capture, on-device speech recognition, file dialogs and playback, and list them as untested instead of implying the build covers them.

- Ask the user to test only the device-only items, and record their report against the matching fix list line.

- Stop iterating on a route after the evidence shows the environment itself lacks the capability, and move to the route that can work instead of shipping another variation of the same fix.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Rebuild from the last build that passed the full fix list when an edit is large, instead of patching a build whose state you have not rechecked.

- Keep the data format stable across versions so a regression in the interface does not also strand data the user already saved.
