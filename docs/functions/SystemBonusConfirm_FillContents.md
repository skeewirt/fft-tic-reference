# SystemBonusConfirm_FillContents

- **Address:** `0x1401961DC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SystemBonusConfirm_FillContents(void *window)`
- **Callers:** not recorded
- **Callees:** NxdTable_GetSetEntries, ItemTable_GetName, sub_14019616C, ConfirmWindow_SetArgs

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the contents text of the chosen bonus for the confirm window.

## Behavior

- V: item links give ItemTable_GetName; special-item links give their caption (+0x14); the lines are joined (sub_14019616C) into the node at +1624 and the count goes to ConfirmWindow_SetArgs.

## State touched

- Calls: [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [ItemTable_GetName](ItemTable_GetName.md), [ConfirmWindow_SetArgs](ConfirmWindow_SetArgs.md)
- Reads: [g_SystemBonusItemContentsTable](../globals/g_SystemBonusItemContentsTable.md)

## Referenced by

- Observed behaviours: [SystemBonusRefreshAndGrant](../behaviors/SystemBonusRefreshAndGrant.md)

## Notes

Name is ours.

## Open questions

None recorded.
