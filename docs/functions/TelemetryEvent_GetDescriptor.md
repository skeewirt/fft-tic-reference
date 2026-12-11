# TelemetryEvent_GetDescriptor

- **Address:** `0x1400E0B2C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryEvent_GetDescriptor(void *accessor, int key, int out[3])`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns an event row's key, its definition key and its property reference count.

## Behavior

- V: writes the entry key, row +0x08 and row +0x10 (the count of the +0x0C array) into three dwords.

## Open questions

None recorded.
