# BattleObjective_GetText

- **Address:** `0x1400FB5B0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *BattleObjective_GetText(unsigned id, int *style)`
- **Callers:** ObjectiveBanner_SetText, sub_1402037A0 (drops the style), BattleStart_ObjectiveTask
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the name of a battle objective and its banner style.

## Behavior

- V: row = NxdTable_GetRowById(47, id); stores boss_banner (+0x8) in the second argument and returns the name (+0x4); with no row the name is empty and the style 0.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_BattleObjectiveTable](../globals/g_BattleObjectiveTable.md)

## Referenced by

- Appears in flows: [ObjectiveBannerAnnounce](../flows/ObjectiveBannerAnnounce.md)
- Called by: [BattleStart_ObjectiveTask](BattleStart_ObjectiveTask.md), [ObjectiveBanner_SetText](ObjectiveBanner_SetText.md)
- Observed behaviours: [ObjectiveBannerStyle](../behaviors/ObjectiveBannerStyle.md)

## Notes

The table's cache pointer is qword_143CDA330 (named g_BattleObjectiveTable); BattleObjective_ShowsTarget is the only other reader.

## Open questions

None recorded.
