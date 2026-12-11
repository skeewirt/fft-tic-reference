# TelemetryStatExtraction_GetDescriptor

- **Address:** `0x1400E044C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryStatExtraction_GetDescriptor(void *accessor, int key, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns a stat extraction row's fields as a descriptor.

## Behavior

- V: returns the key, row +0x04 (0x1400E0509), +0x08 (0x1400E0522), +0x0C (0x1400E053B), +0x14 (0x1400E0554), +0x18 (0x1400E056D) and the string at +0x10 (0x1400E0584).

## Open questions

? what the numbers and the string mean.
