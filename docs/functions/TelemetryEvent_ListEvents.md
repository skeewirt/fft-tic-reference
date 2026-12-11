# TelemetryEvent_ListEvents

- **Address:** `0x1400E08D4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryEvent_ListEvents(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryEvent rows that may be reported.

## Behavior

- V: walks every TelemetryEvent row (133); requires row +0x08 != 0 (0x1400E09CA), skips keys 0 and 8, takes +0x08 as a TelemetryEventDefinition key (0x1400E0A38, lookup at 0x1400E0A6A), and appends the event key when the definition's name string (+0x04) is non-empty.

## State touched

- Reads: [g_TelemetryEventTable](../globals/g_TelemetryEventTable.md)

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
