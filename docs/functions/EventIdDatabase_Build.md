# EventIdDatabase_Build

- **Address:** `0x1401DC338`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventIdDatabase_Build(EventIdDatabase *obj)`
- **Callers:** vtable thunk sub_1401DC218
- **Callees:** sub_1401DD090, sub_1401DC6A8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the event-to-scenario map once: which ScenarioId row holds the dialogue of each event, and which EventId rows have no event number.

## Behavior

- V: once (built flag +144): for every ScenarioId row, every event in the list at +0x04 (count +0x08, column event_ids) is added to the map at object +16 as event -> row key (sub_1401DD090).
- V: then for every EventId row: +4 equal to -1 puts the row key in the list at +120, otherwise sub_1401DC6A8(+4, key) records it.
- V: the array column is read from the row start plus its offset dword, count in the next dword (0x1401DC475).

## State touched

- Reads: [g_ScenarioIdTable](../globals/g_ScenarioIdTable.md)

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Observed behaviours: [ArrayColumnsAreReadFromRowStart](../behaviors/ArrayColumnsAreReadFromRowStart.md), [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md)

## Open questions

None recorded.
