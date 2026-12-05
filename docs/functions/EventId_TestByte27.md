# EventId_TestByte27

- **Address:** `0x140254ABC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int EventId_TestByte27(void)`
- **Callers:** sub_14024C068
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns 0 when event variable 39's EventId row byte +0x27 is non-zero, else 0x10002.

## Behavior

- V: reads the EventId row of event variable 39; byte +0x27 non-zero -> 0, else 0x10002.
- V: the only caller, sub_14024C068, stores the result in dword_142FF9CA4 and goes on to EventCmd_UiDispatch.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [EventCmd_Weather](EventCmd_Weather.md)

## Notes

Answered: the two results are no sound (0) and sound 0x10002; EventCmd_UiDispatch maps 2 through the table at 0x140723730 (entry 2 = 657) and sub_1401D80A8(mgr, 12, 658) opens cue 657 of the common sound bank on sound channel 12 (sub_140254A70 stops it). So a non-zero EventId +0x27 (column no_weather_sound) silences the weather command's ambient sound (see EventCmd_Weather).

## Open questions

? what sound cue 657 of the common sound bank is.
