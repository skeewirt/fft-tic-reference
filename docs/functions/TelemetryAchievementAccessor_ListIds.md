# TelemetryAchievementAccessor_ListIds

- **Address:** `0x1400E1228`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryAchievementAccessor_ListIds(void *accessor, int key)`
- **Callers:** vtable 0x1407030E8 only (the achievement accessor; no direct call in the image)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the TelemetryAchievement rows that have an id text.

## Behavior

- V: appends the key of every row of table 173 whose id_text (+0x10) string is non-empty and whose key lies in 1..0x418.

## Referenced by

- Observed behaviours: [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Notes

Reads one column of the TelemetryAchievement-en table (173).

## Open questions

None recorded.
