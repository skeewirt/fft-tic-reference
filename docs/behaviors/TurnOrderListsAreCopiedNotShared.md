# TurnOrderListsAreCopiedNotShared

- **Kind:** observed behaviour
- **Scope:** engine (turn order display)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TurnList_Build](../functions/TurnList_Build.md), [Battle_TimelineRefresh](../functions/Battle_TimelineRefresh.md), [Unit_ListUsableAbilities](../functions/Unit_ListUsableAbilities.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [sub_14022EFF4](../functions/sub_14022EFF4.md), [TurnPanel_RefreshUnit](../functions/TurnPanel_RefreshUnit.md), [TurnPanel_ResetRows](../functions/TurnPanel_ResetRows.md), [g_TurnList](../globals/g_TurnList.md), [g_TimelineRefreshMask](../globals/g_TimelineRefreshMask.md), [g_TurnPanelRefreshMask](../globals/g_TurnPanelRefreshMask.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every screen that shows who comes next builds a list of its own with TurnList_Build; only the timeline's goes to g_TurnList and is read later.

## Behavior

- V: lists of 40 entries on the stack: BTurn_ForecastIndex, Unit_ListUsableAbilities, Unit_ListLearnedSetAbilities and Battle_TimelineRefresh, which copies its list to g_TurnList. Lists in fixed memory: 0x1437AD240 and 0x143C50B80 (the timeline's texts) and 0x1418A3480 (the preview of a chosen action).
- V: -1 in g_TimelineRefreshMask means 'build the list again'; any other value names the units to fill again. g_TurnPanelRefreshMask is only ever tested against 0 and by one unit's bit.

## Open questions

None recorded.
