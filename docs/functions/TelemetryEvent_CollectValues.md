# TelemetryEvent_CollectValues

- **Address:** `0x1400E0F50`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool TelemetryEvent_CollectValues(void *accessor, int eventKey, int index, void *out)`
- **Callers:** vtable 0x140703010 (the data accessor of the telemetry manager)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Collects the strings of one property reference of an event row.

## Behavior

- V: requires index < event row +0x10 (0x1400E0FE6); the element base is the event row plus the dword at +0x0C (0x1400E100E); element +0 is the kind.
- V: kind 201 (0x1400E1012): element +4 is a TelemetryPropertyValue (132) key (lookup at 0x1400E10C3); every string of that row's string array at +0x04 is appended; the returned bool is (element +4 == 1) (0x1400E10EB).
- V: kind 338 (0x1400E1021): element +4 is a TelemetryObject (314) key, read through sub_1400DFE90 (TelemetryObject_GetName); its name string is appended.
- V: stores 1 at *(out + 32).

## State touched

- Reads: [g_TelemetryEventTable](../globals/g_TelemetryEventTable.md)

## Referenced by

- Resolves registries: [TelemetryPropertyRefKinds](../registries/TelemetryPropertyRefKinds.md)

## Open questions

None recorded.
