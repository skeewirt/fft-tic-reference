# Battle_MenuMoveCursor

- **Address:** `0x140155E04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 Battle_MenuMoveCursor(void *addon, unsigned int page, int row, char keepFocus)`
- **Callers:** Battle_MenuHidePage, sub_1400E7B90, sub_1400E7D2C, sub_1400E7D7C, sub_1400E7DCC, sub_1400E7E1C, sub_1400E7E6C, sub_1400E7EBC, sub_1400E7F0C, sub_1400E82E4, sub_1400E8334, sub_1400E8384, sub_1400E83D4, sub_1400E8424, sub_14010176C
- **Callees:** Battle_MenuPageNode, Battle_MenuPageOfCommand, GUINode_FindDescendant, UIName_Key, UIName_ReleaseKey, sub_1400F5828, sub_1400F5B0C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the glove on a row of one of the battle menu's command pages.

## Behavior

- V: finds the page's node with Battle_MenuPageNode, its six row buttons by name (RadioButton01 to RadioButton06) and the layout of the page with Battle_MenuPageOfCommand, and hands them with the row to the function that moves the cursor (sub_1400F5B0C).
- V: with the fourth argument set, no component is named as the one to focus.
- V (seen live): the unit's own menu (page 0) gets it with row 1 (Abilities) when a command of the Abilities list is picked and again on the way back from the list, and with row -1 when the menu gives way to the target.

## State touched

- Calls: [Battle_MenuPageOfCommand](Battle_MenuPageOfCommand.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1400F5B0C](sub_1400F5B0C.md)

## Open questions

? the last two arguments of sub_1400F5B0C (0 and 1 here).
