# Achievement_LookupTelemetryRow

- **Address:** `0x1400DEFAC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Achievement_LookupTelemetryRow(void *manager, int *outCount, ...)`
- **Callers:** sub_1400DEAC0 (AchievementManager_LoadTelemetryLinks, at 0x1400DEAE6)
- **Callees:** NxdTable_GetRowById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the achievement manager's telemetry descriptor array: one 24-byte descriptor per Achievement row that has a TelemetryAchievement-en row.

## Behavior

- V: walks the Achievement table (195) by index (NxdTable_GetEntryByIndex), every entry, not only key 9. For each: achievement key = the entry key, telemetry key = Achievement +0x04 (0x1400DF104).
- V: looks up the TelemetryAchievement-en row (173, cached at qword_143CDA0B0) by that key (0x1400DF133) and fills the descriptor: +0 achievement key, +4 telemetry key, +8 telemetry +0x1C (0x1400DF1BA), +12 text id of the +0x2C string (a UTF-8 to text-id converter), +16 telemetry +0x38 (icon_id, 0x1400DF22D), +20 byte telemetry +0x3C (hide_until_earned, 0x1400DF1F8), +21 byte telemetry +0x3D (0x1400DF211).
- V: stops after 50 descriptors.
- V: the descriptors are read by AchievementManager_LoadTelemetryLinks (+0, +4), AchievementManager_MergeTelemetryState (+0, +4, +12) and the achievement list (+0, +16, +20). No reader of +8 or +21 was found.

## State touched

- Calls: [NxdTable_GetRowById](NxdTable_GetRowById.md)
- Reads: [g_TelemetryAchievementTable](../globals/g_TelemetryAchievementTable.md)
- Writes: [g_GameAchievementManager](../globals/g_GameAchievementManager.md)

## Referenced by

- Called by: [AchievementManager_LoadTelemetryLinks](AchievementManager_LoadTelemetryLinks.md)
- Observed behaviours: [AchievementClassesMatchByColumn](../behaviors/AchievementClassesMatchByColumn.md)

## Notes

Structure: AchievementTelemetryDescriptor.

## Open questions

? what the descriptor's +8 (telemetry +0x1C) and +21 (telemetry +0x3D) are for.
