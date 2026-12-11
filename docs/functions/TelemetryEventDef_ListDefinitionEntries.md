# TelemetryEventDef_ListDefinitionEntries

- **Address:** `0x1400E0DB0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryEventDef_ListDefinitionEntries(void *accessor, int eventKey, int *outList)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the dword elements of the definition array of an event's definition.

## Behavior

- V: event row -> +0x08 -> TelemetryEventDefinition row; loops definition +0x10 times over the array at the definition plus its +0x0C offset, appending each dword.

## Open questions

None recorded.
