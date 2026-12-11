# TelemetryObject_ListObjects

- **Address:** `0x1400DFA90`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryObject_ListObjects(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryObject rows that may be reported.

## Behavior

- V: walks every TelemetryObject row (314); requires row +0x0C != 0 (0x1400DFB7F), key not 0 and not 109, and a non-empty name string at +0x08 (0x1400DFBE2); appends the key.

## State touched

- Reads: [g_TelemetryObjectTable](../globals/g_TelemetryObjectTable.md)

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
