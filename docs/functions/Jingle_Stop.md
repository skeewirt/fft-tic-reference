# Jingle_Stop

- **Address:** `0x1401D7F4C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Jingle_Stop(void *player, int jingle)`
- **Callers:** sub_1400F4C54
- **Callees:** EventSoundEntry_SetStateById, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stops a jingle: removes its entries from the playing list and sets its sound entry state.

## Behavior

- V: Jingle row of the id; removes the list entries that carry its SoundEnhanced id and calls EventSoundEntry_SetStateById(manager, id).

## State touched

- Calls: [EventSoundEntry_SetStateById](EventSoundEntry_SetStateById.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_JingleTable](../globals/g_JingleTable.md)

## Open questions

None recorded.
