# TelemetryAchievementAccessor_GetField28

- **Address:** `0x1400E175C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_GetField28(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the +0x28 number of a TelemetryAchievement row.

## Behavior

- V: returns row +0x28 (0x1400E17D5).

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
