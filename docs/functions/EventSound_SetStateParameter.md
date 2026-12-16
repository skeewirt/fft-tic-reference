# EventSound_SetStateParameter

- **Address:** `0x1401D721C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventSound_SetStateParameter(int key)`
- **Callers:** sub_1401D6988 (the per-frame sound update)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_14009B298

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the event sound state parameter from a SeadStateParameter key.

## Behavior

- V: when g_ShopModeGate == 1: stores the value at +1312 and, when SeadStateParameter (table 235) has that key, calls sub_14009B298(qword_143CD9B60, "enhanced_event_state", (float) row +8).
- V: the row dword +8 is read with a convert-to-float (0x1401D72A1 and 0x1401D72B4) and passed as the third argument to the sound manager call named 'enhanced_event_state'; +0 and +4 of the row are never read. The battle twin is BattleSound_SetStateParameter.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [GameSoundManager_InitBanks](GameSoundManager_InitBanks.md), [SoundManager_Update](SoundManager_Update.md)
- Observed behaviours: [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md)

## Notes

Its caller (the 0x18 offset is read there, not in this body): in battle state 52, when the loaded event dword_140782A94 differs from the remembered one (+1320), it passes EventId +0x18 (sead_state_parameter) of that event, 1 when the row is missing; outside state 52 it passes 0 once.

## Open questions

None recorded.
