# TownNewsMessages

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [sub_140346524](../functions/sub_140346524.md), [sub_14028B510](../functions/sub_14028B510.md), [TavernRumour_NotifyNew](../functions/TavernRumour_NotifyNew.md), [Errand_NotifyNew](../functions/Errand_NotifyNew.md), [Errand_IsAnnounced](../functions/Errand_IsAnnounced.md), [Town_CountsForNotices](../functions/Town_CountsForNotices.md), [Tavern_HasNewEntries](../functions/Tavern_HasNewEntries.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The messages that tell of new stock, rumours and errands when the world map comes up: each is counted over the game's own towns only.

## Behavior

- V: sub_140346524 (from WorldMap_RunSettlementActions and two more) calls sub_14028B510 (stock), TavernRumour_NotifyNew and Errand_NotifyNew. Each walks its entries, and for each entry the towns, until one counts (Town_CountsForNotices) and has it: towns 0 to 14 for stock, 0 to 42 for the other two.
- V: an entry has two bytes in the block at 0x1411A7280: its new mark and 'not told yet'. The second is cleared when the entry is found in a town; the entry is counted when the first is set too.
- V: the counts go to the message list of the UI manager as {1550, n} for stock, {1551, n} for rumours, {1552, n} for errands ({1553, errands, units} for errands that are done).
- V: bytes 0x1411A7280 (shops) and 0x1411A7281 (taverns) say that something new is about; Tavern_HasNewEntries clears them when no town that counts has a new entry left, by the same loops, and works out the marks of the town the player stands in.

## Open questions

None recorded.
