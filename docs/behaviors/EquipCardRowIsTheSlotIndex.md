# EquipCardRowIsTheSlotIndex

- **Kind:** observed behaviour
- **Scope:** engine (Status screen, Equip & Abilities)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [sub_1400ED3E8](../functions/sub_1400ED3E8.md), [UnitEquipPanel_StepCursor](../functions/UnitEquipPanel_StepCursor.md), [StatusScreen_EquipInput](../functions/StatusScreen_EquipInput.md), [sub_1403358FC](../functions/sub_1403358FC.md), [sub_1403331F8](../functions/sub_1403331F8.md), [Party_SetSlotItem](../functions/Party_SetSlotItem.md), [PartyMenu_EquipAbilityWord](../functions/PartyMenu_EquipAbilityWord.md), [EquipAbilityList_Build](../functions/EquipAbilityList_Build.md), [EquipAbilityList_FillEntry](../functions/EquipAbilityList_FillEntry.md), [EquipAbilityList_RefreshMarks](../functions/EquipAbilityList_RefreshMarks.md), [sub_140336444](../functions/sub_140336444.md), [EquipItemList_Build](../functions/EquipItemList_Build.md), [EquipItemList_BuildSorted](../functions/EquipItemList_BuildSorted.md), [StatusPanel_ShowSlotDetail](../functions/StatusPanel_ShowSlotDetail.md), [UnitEquipPanel_FillSlot](../functions/UnitEquipPanel_FillSlot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

On the Equip & Abilities card the cursor row is used directly as the slot: rows 0..4 are the item words +84 + 2 * row of the selected party unit's menu record, rows 5..9 its ability words (the same word array: +84 + 2 * row), with no table between. Every reader takes the row from sub_1400ED3E8 or from the panel byte itself.

## Behavior

- V: sub_1403358FC sets a picked item with sub_1403331F8(row, item) (the item writer Party_SetSlotItem with slot = row) and a picked ability with PartyMenu_EquipAbilityWord(row - 5, ...).
- V: EquipAbilityList_FillEntry marks an entry equipped when its id equals the unit's word +84 + 2 * row; EquipAbilityList_Build picks the list (row 6 the commands, rows 7..9 the passive tabs, row - 5 as the kind); EquipItemList_Build and EquipItemList_BuildSorted pick the equipment category from the row (rows 0 and 1 the weapons, rows 2..4 the order list row - 1).
- V: the previews (sub_140336444) write the candidate into a copy at the row's word, StatusPanel_ShowSlotDetail shows the request copy's entry of the row, UnitEquipPanel_FillSlot draws row 5 + index with the slot-kind icon of UIEquipAbilitySlot row 5 + index.
- V: rows 10 and 11 take the equipment branch of the confirm and have no list or preview.
- V (seen live 2026-12-11): what a row draws is only the request copy's entry for it: an ability entry written there (AbilityRow_FillFromKey) and UnitEquipPanel_Refresh showed that ability's icon and name in the support and reaction rows.

## Open questions

? the screens other than Status that build the panel (UnitEquipPanel_Init has four callers).
