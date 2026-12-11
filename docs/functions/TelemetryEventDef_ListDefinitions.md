# TelemetryEventDef_ListDefinitions

- **Address:** `0x1400E05A0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryEventDef_ListDefinitions(void *accessor, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the keys of the TelemetryEventDefinition rows.

## Behavior

- V: walks every TelemetryEventDefinition row (131); requires row +0x08 != 0 (0x1400E068F), key not 0 and not 8; appends the key.

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Open questions

None recorded.
