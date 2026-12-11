# TelemetryStatExtraction_List

- **Address:** `0x1400E02B0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryStatExtraction_List(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryStatExtraction rows.

## Behavior

- V: walks every TelemetryStatExtraction row (318); requires row +0x04 != 0, key not 0 and not 50; appends the key.

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
