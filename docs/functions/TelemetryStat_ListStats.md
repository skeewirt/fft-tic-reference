# TelemetryStat_ListStats

- **Address:** `0x1400DFF34`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryStat_ListStats(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryStat rows that may be reported.

## Behavior

- V: walks every TelemetryStat row (134); requires row +0x08 != 0 (0x1400E0023), key not 0 and not 1050, and a non-empty name string at +0x04 (0x1400E0089); appends the key.

## State touched

- Reads: [g_TelemetryStatTable](../globals/g_TelemetryStatTable.md)

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
