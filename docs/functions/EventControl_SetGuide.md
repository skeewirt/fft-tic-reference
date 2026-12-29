# EventControl_SetGuide

- **Address:** `0x1401DB560`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventControl_SetGuide(void *control, uint guide)`
- **Callers:** EventScript_Run (opcode 0xAF)
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByKeyIndex, NxdTable_GetEntryCount, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a running scene a row of buttons of its own.

## Behavior

- V: `guide` is a first key of nxd.UIButtonGuide and is kept at +28 (0: none); EventControl_UpdateGuide shows it in place of the event's own rows.
- V: byte +56 becomes 1 when one of the row's buttons is action 91 (auto-advance), else 0: with a row of its own only then does that action work in the scene (EventControl_RunningTick).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeyIndex](NxdTable_GetEntryByKeyIndex.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Was sub_1401DB560.

## Open questions

None recorded.
