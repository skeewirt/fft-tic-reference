# UnitEquipPanel_FillSlot

- **Address:** `0x14029643C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int64_t UnitEquipPanel_FillSlot(void *row, void **slot, const uint8_t *view, char index, int kind)`
- **Callers:** UnitEquipPanel_Refresh
- **Callees:** UICell_SetCommandIcon, UICell_SetAbilityIcon, UITable_GetRowByKey, ItemCell_SetItem

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one row of the Equip & Abilities panel: an equipment row (kind 0) with its item cell, or an ability row (kind 1) with the name and icon of the ability or command its slot holds.

## Behavior

- V: kind 0: ItemCell_SetItem(row + 24, slot + 1, the view's dword +172 + 16 * index, show_empty); the row's flag is the view's byte +180 + 16 * index. show_empty is 1 only for index 0 or 1 (the hands) while the view's hand-layout byte +695 is 0: an empty hand row then reads 'Nothing Equipped', an empty head, body or accessory row (index 2..4) is drawn blank (seen 2026-12-11: an empty head row blank, empty hands with the text).
- V: kind 1: the view's entry is +252 + 88 * index; when its byte +324 + 88 * index is set the name comes from UICell_SetCommandIcon (a command), else from UICell_SetAbilityIcon (an ability), both given row + 24, the icon widget slot[1], the id (+320 + 88 * index), the text widget slot[2] and the entry; the row's flag is the entry byte +332 + 88 * index.
- V: kind 1 with slot[6] set: the slot's frame takes the icon of UITable_GetRowByKey(62, index + 5) (row 5 when the view's byte +692 is 2) into slot[6] +248.
- V: it ends by calling the row's own function at vtable +56 with slot[0] and the flag.

## State touched

- Calls: [UICell_SetCommandIcon](UICell_SetCommandIcon.md), [UICell_SetAbilityIcon](UICell_SetAbilityIcon.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [ItemCell_SetItem](ItemCell_SetItem.md)

## Referenced by

- Called by: [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md)
- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md), [EquipCardSlotSymbolsAreSheetParts](../behaviors/EquipCardSlotSymbolsAreSheetParts.md)

## Notes

Was sub_14029643C (hand-written sheet replaced: it said another kind returns at once, but the row function is called for every kind). Whole function read (2026-12-10). Index 0..4 of the ability rows are the job command, the second command, the reaction, the support and the movement (panel rows 5..9).

## Open questions

? what the flag passed to the row function draws.
