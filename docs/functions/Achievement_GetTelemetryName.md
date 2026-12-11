# Achievement_GetTelemetryName

- **Address:** `0x1400DF6D4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *Achievement_GetTelemetryName(int achievementKey)`
- **Callers:** 0x1400D8E6C, 0x14017B20C (AchievementList_FillRow), 0x14017B484 (achievement list UI)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the display name of an achievement from its TelemetryAchievement-en row.

## Behavior

- V: finds the descriptor whose field 0 equals the achievement key, fetches the TelemetryAchievement-en row named by descriptor field 1 and returns the string column at +0x30 (the name).

## Referenced by

- Called by: [AchievementList_FillRow](AchievementList_FillRow.md)

## Open questions

None recorded.
