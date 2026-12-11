# TelemetryDb_BuildStats

- **Address:** `0x1400A27A4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryDb_BuildStats(TelemetryDatabase *db)`
- **Callers:** not recorded
- **Callees:** TelemetryStatType_ToPropertyKind, TelemetryProperty_Parse, TelemetryDb_FindEventDefinition, TelemetryDb_FindProperty

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the stat definitions and the stat extractions of the telemetry database from the TelemetryStat and TelemetryStatExtraction rows.

## Behavior

- V: for each stat (accessor slots +104 / +112): value_type (descriptor +4, row +0x08) goes through TelemetryStatType_ToPropertyKind; start_value (row +0x18) is parsed with that kind (TelemetryProperty_Parse), and the two optional value strings (rows +0x10 and +0x14) are parsed the same way when not empty; the record (key, value_type, row +0x0C, the byte row +0x1D, the parsed values) goes into the table at db +408.
- V: for each stat extraction (slots +120 / +128): telemetry_event_definition (row +0x04) is looked up with TelemetryDb_FindEventDefinition; telemetry_property (row +0x08) and telemetry_property_2 (row +0x14) with TelemetryDb_FindProperty; match_value (row +0x10) is parsed with the value_kind of telemetry_property; row +0x0C and telemetry_stat (row +0x18) are kept; the record is filed under the event definition (table at db +368).

## State touched

- Calls: [TelemetryStatType_ToPropertyKind](TelemetryStatType_ToPropertyKind.md), [TelemetryProperty_Parse](TelemetryProperty_Parse.md), [TelemetryDb_FindEventDefinition](TelemetryDb_FindEventDefinition.md), [TelemetryDb_FindProperty](TelemetryDb_FindProperty.md)

## Referenced by

- Called by: [TelemetryDb_BuildFromAccessor](TelemetryDb_BuildFromAccessor.md)

## Notes

Name is ours (IDB: sub_1400A27A4). The 'row +0x..' offsets are the table rows' columns, which the accessor's GetDescriptor methods copy into the descriptors this function reads; the function itself reads only descriptor fields.

## Open questions

? what the stat's row +0x0C and the extraction's row +0x0C select (stock: 2 and 1).
