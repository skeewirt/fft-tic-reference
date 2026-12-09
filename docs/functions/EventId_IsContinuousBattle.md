# EventId_IsContinuousBattle

- **Address:** `0x1402479A0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool EventId_IsContinuousBattle(unsigned int event)`
- **Callers:** WorldWalk_RunTask (two sites), WorldMap_TravelOrStartEvent, ClassicMenu_RunScreenStack
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether an event's EventId row links a continuous battle (a link of kind 289 with a non-zero row).

## Behavior

- V: 0 gives false. Looks up the event's row of nxd table 156 (EventId); no row gives false; true when the row's link kind (word +16) is 289 and the linked row number (dword +20) is not 0.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [WorldMap_TravelOrStartEvent](WorldMap_TravelOrStartEvent.md)

## Notes

Was sub_1402479A0.

## Open questions

None recorded.
