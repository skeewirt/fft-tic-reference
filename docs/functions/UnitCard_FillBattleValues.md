# UnitCard_FillBattleValues

- **Address:** `0x1402C25E0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitCard_FillBattleValues(int slot, UnitCardRecord *card)`
- **Callers:** RosterCell_RefreshUnit
- **Callees:** BattleUnit_GetControlKind, StatusList_BuildFromSet, Status_ListCategory

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the part of a unit's card in the menus that only a battle has: its statuses with their timers, and who plays it.

## Behavior

- V: first empties that part: the icon list (+0xFC, 40 bytes) and its count (+0x124), the status bytes (+0x128), the timers (+0x130), the unit flags (+0x140) = 0, the control kind (+0x144) = 0xFF.
- V: goes on only while one of the dwords 0x142FF9F30 and 0x142FF9F34 is not 0 and the slot is 0 to 20.
- V: copies from the unit's battle record the five status bytes (+0x61), the 16 timers (+0x66) and the flag word (+0x1F8); the control kind comes from BattleUnit_GetControlKind.
- V: the icon list takes the unit's statuses in display order (StatusList_BuildFromSet) whose list category is 1 or 2 (Status_ListCategory), all but status 23 (Critical).

## State touched

- Calls: [BattleUnit_GetControlKind](BattleUnit_GetControlKind.md), [StatusList_BuildFromSet](StatusList_BuildFromSet.md), [Status_ListCategory](Status_ListCategory.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)
- Writes: [UnitCardRecord.status_icons](../structs/UnitCardRecord.md#status_icons), [UnitCardRecord.control_kind](../structs/UnitCardRecord.md#control_kind)

## Notes

Source: exe code read 2026-12-26. 406 bytes, read whole. RosterCell_RefreshUnit gives it the battle slot from the menu record's word +0x2C.

## Open questions

? which screens set the two dwords (the Units screen of a battle is one: I).
