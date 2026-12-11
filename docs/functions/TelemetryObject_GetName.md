# TelemetryObject_GetName

- **Address:** `0x1400DFE90`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *TelemetryObject_GetName(void *accessor, int key)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the name string of a TelemetryObject row.

## Behavior

- V: returns the string at row +0x08.

## Open questions

None recorded.
