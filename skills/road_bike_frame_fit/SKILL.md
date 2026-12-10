# Road Bike Frame Fit

## Gather measured dimensions first

- Ask for the rider's measured inseam before you judge any frame, and record height and arm length only when the rider gives them.

- Treat any missing inseam as an open requirement, and mark every fit verdict provisional until that measurement arrives.

- Never fill a missing inseam with a typical value for the rider's height, and never present a verdict built on that guess as final.

- Use inseam multiplied by 0.883 only as a starting estimate for saddle height, and check that estimate against the frame's real adjustment range.

## Check the frame against official geometry

- Read the maker's official geometry chart for the exact model and size, and use that chart over retailer summaries, size guides and similar models.

- Ignore the nominal size number and the maker's height range as proof of fit, because a sloping frame can be much smaller than its number suggests.

- Compare standover height with measured inseam, and treat a standover above inseam as a physical block rather than a preference to trade away.

- Compare the frame's minimum saddle height with the estimated saddle height, and flag a result with only a few millimetres of margin as marginal rather than clear.

- Read stack, reach and seat angle together, because a taller stack raises the bars, a longer reach lengthens the cockpit, and a slacker seat angle moves the saddle rearward.

- Mark any geometry field you cannot find in the official chart as unconfirmed, and do not borrow it from another size or model.

- Run the numbers through the deterministic checker before giving a verdict: write the geometry as JSON ({name, standover_mm, stack_mm, reach_mm}) and run `python3 ~/workspace/tools/frame_fit_check.py <json>` (rider inseam defaults to 720mm; exit 0 = fit, 2 = fail, 3 = provisional when standover is missing). A standover at or above the inseam fails regardless of preference or price. Added in retro 2026-11-15, candidate F.

## Judge the cockpit as a system

- Set saddle height and fore-aft position first, then judge the cockpit, because saddle position changes the distance to the bars.

- Calculate cockpit length as frame reach plus stem length plus handlebar reach, and test each change against that total rather than against one part alone.

- Prefer a separate stem over an integrated bar and stem while fit is unconfirmed, because a separate stem lets you change length cheaply after assembly.

- Check bar width, bar reach and lever reach adjustment separately from cockpit length, because a bar can be the right length while its levers stay out of reach.

- Recalculate every number that affects a ranking or a verdict before you present it, and check the arithmetic a second time when a number decides an exclusion.

- State each verdict as pass, marginal or fail, name the dimension that decides it, and say what adjustment would change a marginal result.

- When a correction changes an earlier verdict, say plainly which assumption changed and how the verdict changes, and keep the corrected reasoning in the same answer.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a test ride or a professional bike fit when the numbers sit near a limit, because a short ride can settle a marginal stack or reach question.

- Offer a shorter stem, a shorter reach bar or a different seatpost offset as the first remedy for a long cockpit, and recheck the total after each change.

- Offer a frame with a lower stack when the rider wants a deeper forward position, because spacers and stem angle can only recover part of a tall front end.
