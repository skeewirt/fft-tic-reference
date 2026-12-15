# StatusScreen_RefreshList

- **Address:** `0x140115C78`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_RefreshList(void *screen, int64_t a2, int64_t a3)`
- **Callers:** EquipItemList_Build, EquipAbilityList_Build
- **Callees:** sub_140129190, sub_140129EDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the Status screen's list widget take the rows a list builder has just filled: the last step of the card's item and ability list builds.

## Behavior

- V: takes the screen's list object at +96 and returns at once when there is none.
- V: when the list's node at +3616 exists and its dword +648 is above 0, it calls sub_140129190(list, the list's dword +10112, a3) first.
- V: then sub_140129EDC(list, the dword +10112) and sets the list's byte +4905 to 1.
- V: two callers, EquipItemList_Build and EquipAbilityList_Build, each right after its EquipItemList_FillEntry / entry loop; both pass the screen object [[0x143CD9DA8] + 16] + 88.
- V (seen live 2026-12-14): called again after an item list's words were rewritten, its count set (sub_1400ED328) and its rows filled again, the list showed the new rows.
- I: the dword +10112 is the list's first visible row and the node at +3616 its scroll bar (a positive +648 = rows to scroll); the byte +4905 asks for a redraw.

## Referenced by

- Called by: [EquipAbilityList_Build](EquipAbilityList_Build.md), [EquipItemList_Build](EquipItemList_Build.md)

## Notes

The name is ours (the database label was sub_140115C78). a2 is not read.

## Open questions

? what sub_140129190 and sub_140129EDC do with the list.
