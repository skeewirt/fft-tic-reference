# TelemetryStat_GetDescriptor

- **Address:** `0x1400E0108`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryStat_GetDescriptor(void *accessor, int key, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns a stat row's fields as a descriptor.

## Behavior

- V: returns the key, the name string +0x04 (0x1400E01A9), row +0x08 (0x1400E0206), row +0x0C (0x1400E0238), the byte at +0x1D (0x1400E021F), and the strings at +0x18 (0x1400E0254), +0x14 (0x1400E0275) and +0x10 (0x1400E0291).

## Open questions

? what the numbers at +0x08 / +0x0C, the byte at +0x1D and the three strings mean.
