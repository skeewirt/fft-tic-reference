# EventCmd_Weather

- **Address:** `0x14024C068`
- **Area:** [Event commands](../areas/event-commands.md)
- **Prototype:** `void EventCmd_Weather(int code)`
- **Callers:** sub_14023A0B4, sub_14024BD34, sub_14024C7F8, MapBlock_LoadTask (the map load, with 0x8B)
- **Callees:** EventId_TestByte27, EventCmd_UiDispatch, sub_140254A70, sub_14024C310

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the weather commands of an event script.

## Behavior

- V: 0x89 / 0x8A set the effect level dword_142FF9D20 = 2 / 1 (duration 60); 0x89 also starts the ambient sound EventId_TestByte27() (stored in dword_142FF9CA4, played by EventCmd_UiDispatch when byte_142FEC52A is set).
- V: 0x8B picks by the weather level (scene variable 35 & 7): below 2 stops the sound (sub_140254A70) and recurses with 0x54; 2 -> 0x7E or 0x7C; 3 -> 0x53 or (sound + 0x55); 4 -> 0x7D, 0x8A and the sound, or 0x7F.
- V: other byte codes set byte_140D40472 / byte_140D40473 / byte_140D4059E and call sub_14024C310.

## State touched

- Calls: [EventId_TestByte27](EventId_TestByte27.md), [EventCmd_UiDispatch](EventCmd_UiDispatch.md)

## Referenced by

- Called by: [MapBlock_ResetScene](MapBlock_ResetScene.md)
- Observed behaviours: [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md), [MapWeatherKind](../behaviors/MapWeatherKind.md)

## Notes

The command codes 0x89 and 0x8B are reached through the switch's comparisons and subtractions, not as immediates in the body.

## Open questions

? what each code draws.
