# TelemetryProperty_ListProperties

- **Address:** `0x1400E0C14`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryProperty_ListProperties(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryProperty rows that may be reported.

## Behavior

- V: walks every TelemetryProperty row (130); requires row +0x08 != 0 (0x1400E0D03), key not 0 and not 28; appends the key.

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
