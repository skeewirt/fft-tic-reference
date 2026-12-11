# UIEquipAbilitySlotFeedsIconAndSubTabs

- **Kind:** observed behaviour
- **Scope:** engine (equipment screens)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [EquipSlotList_SetSubTabs](../functions/EquipSlotList_SetSubTabs.md), [JobScreen_ShowJobAbilities](../functions/JobScreen_ShowJobAbilities.md), [sub_140197BCC](../functions/sub_140197BCC.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UIEquipAbilitySlot table (62) gives each equipment or ability slot its symbol part number and the two UISubTab keys that build the slot list's tabs.

## Behavior

- V: seven functions fetch a row by slot (UITable_GetRowByKey 62): JobChangeAddon_OpenAbilityTab (called by JobScreen_ShowJobAbilities), sub_140197BCC, sub_140294A44, UnitEquipPanel_Refresh, UnitEquipPanel_FillSlot, sub_1402A4868 and sub_1402A62E4.
- V: icon (+0x8) is written into a symbol node's part number (+0xF8) by JobChangeAddon_OpenAbilityTab, sub_140294A44, UnitEquipPanel_Refresh, UnitEquipPanel_FillSlot and sub_1402A4868.
- V: ui_sub_tab (+0x4): sub_1402A62E4 passes it to the list's tab builder (sub_1402A876C) and to UITable_GetRowCount(61, key) (UISubTab); more than one row shows the tab arrows.
- V: ui_sub_tab_2 (+0xC): sub_140197BCC, on its notification 6, passes it to EquipSlotList_SetSubTabs for the slot at +7644 of its owner, which rebuilds the tabs the same way. Stock: 24..27 on the hand, head, body and accessory rows, 0 elsewhere. Row +0x0 is read by none of the seven.

## Open questions

None recorded.
