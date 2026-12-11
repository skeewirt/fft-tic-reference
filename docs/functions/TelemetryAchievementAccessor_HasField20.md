# TelemetryAchievementAccessor_HasField20

- **Address:** `0x1400E19B8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_HasField20(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a TelemetryAchievement row's +0x20 is non-zero.

## Behavior

- V: returns (row +0x20 != 0) (0x1400E1A2A).

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
