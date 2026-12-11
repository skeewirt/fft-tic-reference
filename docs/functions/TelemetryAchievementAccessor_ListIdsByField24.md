# TelemetryAchievementAccessor_ListIdsByField24

- **Address:** `0x1400E13D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_ListIdsByField24(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the TelemetryAchievement rows whose +0x24 equals an argument.

## Behavior

- V: the same walk as TelemetryAchievementAccessor_ListIds, keeping only rows whose +0x24 equals the argument (0x1400E152B).

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
