# TelemetryEventDef_GetDescriptor

- **Address:** `0x1400E073C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryEventDef_GetDescriptor(void *accessor, int key, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns an event definition row's fields as a descriptor.

## Behavior

- V: returns the key, the name string +0x04, row +0x08 (0x1400E0821) and the array at +0x0C (count = row +0x10 at 0x1400E0842, elements 4 bytes).

## Open questions

? what the number at +0x08 and the array elements mean.
