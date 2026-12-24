# TavernRumour_NotifyNew

- **Address:** `0x14036F440`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void TavernRumour_NotifyNew(void)`
- **Callers:** sub_140346524
- **Callees:** Town_CountsForNotices, TavernRumour_IsAvailable

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the rumours a town the player knows has begun to tell and queues the message about them.

## Behavior

- V: walks rumour ids 0..63 and for each the towns 0..42: the first town for which Town_CountsForNotices and TavernRumour_IsAvailable both hold ends the search.
- V: when the second byte of the rumour's pair (0x1411A7280 + 26 + 2 * id, not told yet) is set it is cleared; when the first (its new mark) is set too, the rumour is counted and byte 0x1411A7281 (something new in the taverns) becomes 1.
- V: with a count above 0 it appends an entry {1551, count} to the message list of the UI manager (g_GameUIManager +328..+344).

## State touched

- Calls: [Town_CountsForNotices](Town_CountsForNotices.md), [TavernRumour_IsAvailable](TavernRumour_IsAvailable.md)

## Referenced by

- Called by: [sub_140346524](sub_140346524.md)
- Observed behaviours: [TownNewsMessages](../behaviors/TownNewsMessages.md)

## Notes

Two loops of the same shape stand beside it: sub_14028B510 (the shops' stock, message 1550) and Errand_NotifyNew (errands, message 1552).

## Open questions

None recorded.
