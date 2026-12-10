# Programme Entry Verification

## Treat search hits as leads

- Treat keyword search results, parsed schedule PDFs and snippet text as leads that locate a candidate entry, never as the confirmed title, time or room.

- Match a lead to its entry by its stable identifier, such as a session or abstract number, before using any text the lead carries.

- Expect a search hit under one identifier to carry the title of a different entry, and discard the hit when the opened entry disagrees.

## Open the entry itself

- Open the entry directly in the official programme, abstract app or organiser listing and read its title, presenters, time and room from that page.

- Cross-check at least two fields from the opened entry against the schedule, such as identifier plus time, or identifier plus room, before presenting the entry.

- Present only what the opened entry shows, and say which source you opened so the user can follow the same path.

## Report the check honestly

- Label times or orders you derived from a schedule grid as estimates, and keep them separate from times the entry itself states.

- Correct an earlier answer in the same message thread as soon as an opened entry contradicts it, naming the field that was wrong.

- Report a zero hit count for a keyword only after searching the source the count came from, and name that source with the count.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer the organiser official programme or abstract app over a third party agenda copy when both exist, because entry identifiers stay stable there.

- Save the opened entry link beside the note you keep, so a later schedule question reopens the entry instead of repeating the search.
