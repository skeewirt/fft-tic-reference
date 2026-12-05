# EquipSlotList_SetSubTabs

- **Address:** `0x1402A5E38`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipSlotList_SetSubTabs(void *list, int subTabKey)`
- **Callers:** sub_140197BCC (its notification 6)
- **Callees:** sub_1402A876C, UITable_GetRowCount, sub_1402A5108

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the tab row of an equipment or ability slot list from a UISubTab key and shows the tab arrows when there is more than one tab.

## Behavior

- V: it builds the tabs the same way the list's own setup does: through sub_1402A876C and UITable_GetRowCount(61, key) (UISubTab); more than one row shows the tab arrows (sub_1402A5108).

## State touched

- Calls: [UITable_GetRowCount](UITable_GetRowCount.md)

## Referenced by

- Observed behaviours: [UIEquipAbilitySlotFeedsIconAndSubTabs](../behaviors/UIEquipAbilitySlotFeedsIconAndSubTabs.md)

## Notes

Name is ours (was sub_1402A5E38). Its argument comes from the UIEquipAbilitySlot column ui_sub_tab_2 (+0xC); the list's own setup sub_1402A62E4 uses ui_sub_tab (+0x4).

## Open questions

None recorded.
