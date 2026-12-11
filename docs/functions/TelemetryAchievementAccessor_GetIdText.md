# TelemetryAchievementAccessor_GetIdText

- **Address:** `0x1400E15A4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_GetIdText(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the id text of a TelemetryAchievement row.

## Behavior

- V: returns the +0x10 string.

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
