# Errand_NotifyNew

- **Address:** `0x1402EDF94`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Errand_NotifyNew(void)`
- **Callers:** sub_140346524
- **Callees:** Town_CountsForNotices, Errand_IsOffered, Errand_IsAnnounced

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the errands a town the player knows has begun to offer and queues the message about them.

## Behavior

- V: walks errand ids 0..95 and for each the towns 0..42: the first town for which Town_CountsForNotices and Errand_IsOffered both hold ends the search.
- V: when the second byte of the errand's pair (0x1411A7280 + 154 + 2 * id, not told yet) is set it is cleared; the errand is counted when Errand_IsAnnounced holds and its first byte (its new mark) is set, and byte 0x1411A7281 becomes 1.
- V: with a count above 0 it appends an entry {1552, count} to the message list of the UI manager.

## State touched

- Calls: [Town_CountsForNotices](Town_CountsForNotices.md), [Errand_IsOffered](Errand_IsOffered.md), [Errand_IsAnnounced](Errand_IsAnnounced.md)

## Referenced by

- Called by: [sub_140346524](sub_140346524.md)
- Observed behaviours: [TownNewsMessages](../behaviors/TownNewsMessages.md)

## Open questions

None recorded.
