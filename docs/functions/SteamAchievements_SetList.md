# SteamAchievements_SetList

- **Address:** `0x1400AB874`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SteamAchievements_SetList(AchievementList *list)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the achievement list and marks the achievements that count toward the master one.

## Behavior

- V: stores the list (object +80) and sets bit (platform id) of the required set at +224 for every entry whose byte +16 is set (telemetry_achievement != 0); ids must be below 1000.

## Notes

Name is ours (IDB: sub_1400AB874).

## Open questions

None recorded.
