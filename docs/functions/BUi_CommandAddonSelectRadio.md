# BUi_CommandAddonSelectRadio

- **Address:** `0x140156730`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char BUi_CommandAddonSelectRadio(void *addon, int row, char keep_focus)`
- **Callers:** sub_1400E7C90, sub_140155FE8, sub_140156894
- **Callees:** sub_1400F5828, UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey, sub_1400F5B0C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the Abilities menu's cursor to a row: the row the battle menu selected is shown as the cursor row of ActionMenu.

## Behavior

- V: does nothing unless sub_1400F5828(addon + 48, 12, 0, 0) says the screen takes it; then finds RadioButton01..04 under ActionMenu (addon +80), stores the row at addon +5612 and calls sub_1400F5B0C(keep_focus ? 0 : the widget at addon +24, the four rows, 4, row, 0, 1).
- V: sub_1400F5B0C takes any count; with row 4 and a count of 4 it focuses no node and plays CursorOut on all four, so the finger cursor disappears (seen live 2026-12-09 on a fifth command).

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1400F5B0C](sub_1400F5B0C.md)

## Notes

sub_1400E7C90 is the battle message handler that passes the battle menu's row; sub_140155FE8 hides ActionMenu (row -1); sub_140156894 is the input path.

## Open questions

None recorded.
