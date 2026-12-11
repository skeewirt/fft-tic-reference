# TelemetryStat_GetName

- **Address:** `0x1400E1190`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *TelemetryStat_GetName(void *accessor, int key)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the name string of a TelemetryStat row.

## Behavior

- V: returns the string at row +0x04 (vtable slot 1 of 0x140703010).

## Open questions

None recorded.
