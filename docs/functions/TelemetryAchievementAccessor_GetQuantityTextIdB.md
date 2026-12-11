# TelemetryAchievementAccessor_GetQuantityTextIdB

- **Address:** `0x1400E191C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_GetQuantityTextIdB(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the text id of the +0x2C string of a TelemetryAchievement row.

## Behavior

- V: returns the text id of the +0x2C string (the same job as the function at 0x1400E1884).

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
