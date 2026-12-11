# TelemetryAchievementAccessor_GetField0C

- **Address:** `0x1400E16CC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_GetField0C(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the +0x0C number of a TelemetryAchievement row.

## Behavior

- V: returns row +0x0C (0x1400E1745).

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
