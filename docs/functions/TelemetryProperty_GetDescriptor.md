# TelemetryProperty_GetDescriptor

- **Address:** `0x1400DFD8C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryProperty_GetDescriptor(void *accessor, int key, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns a property row's fields as a descriptor.

## Behavior

- V: refuses keys 0 and 28; returns the key, the name string at row +0x04 and row +0x08 (into descriptor +4).

## Open questions

? what the number at row +0x08 means.
