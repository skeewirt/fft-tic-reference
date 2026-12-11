# TelemetryObject_GetDescriptor

- **Address:** `0x1400DFC64`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryObject_GetDescriptor(void *accessor, int key, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns an object row's fields as a descriptor.

## Behavior

- V: returns the key, the name string (+0x08, 0x1400DFD02), row +0x0C (0x1400DFD57) and row +0x10 (0x1400DFD6E), and clears a byte at descriptor +20.

## Open questions

? what the returned +0x0C and +0x10 numbers mean.
