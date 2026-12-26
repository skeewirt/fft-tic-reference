# UnitEquipPanel_StepCursor

- **Address:** `0x140295EE0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool UnitEquipPanel_StepCursor(uint8_t *panel, uint8_t *event, uint32_t input_a, uint32_t input_b)`
- **Callers:** StatusScreen_EquipInput
- **Callees:** sub_1400F6D58, sub_1400F6DD4, GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the Equip & Abilities card's cursor row one step for the pad, and to the row under the pointer; the only per-frame writer of the row.

## Behavior

- V: the row is the byte panel +2900; column = row / 5 (0 equipment, 1 abilities), line = row % 5 (+ row / 10). For rows below 10 a horizontal step (sub_1400F6D58 on the column, 0..1) moves to the same line of the other column.
- V: a vertical step (sub_1400F6DD4 on the line, 0..4) wraps: down from line 4 goes to line 0, up from line 0 to line 4. With the hand-layout byte +2901 set (one weapon over both hand rows) the equipment column's line runs 1..4 (row 0 counts as line 1) and line 1 is the row (dword +2368 <= 0): 1 when +2368 (the item id row 0 shows) is 0 or less, else 0; rows 0 and 1 are one stop and down from line 4 wraps to it (corrected 2026-12-11: the -1 the variable starts with is used only while the byte is clear, where it is never read). Seen 2026-12-11: the byte was set on a Knight holding an Iron Sword with Doublehand set.
- V: after the pad step, when the dword +2024 (the radio-button menu's hovered index, -1 when the pointer is on no row) is 0 or more and differs from the row, the row becomes that index: a pointer over a row moves the cursor through this same function.
- V: when the row changed it writes +2900, focuses the row's node (panel +72 + 56 * row, for rows up to 11) with GUICore_FocusNode, writes the event's byte +8 = 1 and dword +4 = the row, and returns 1; else 0.

## State touched

- Calls: [sub_1400F6D58](sub_1400F6D58.md), [sub_1400F6DD4](sub_1400F6DD4.md), [GUICore_FocusNode](GUICore_FocusNode.md)

## Referenced by

- Called by: [StatusScreen_EquipInput](StatusScreen_EquipInput.md)
- Observed behaviours: [DoublehandHidesTheOtherHand](../behaviors/DoublehandHidesTheOtherHand.md), [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Read whole (2026-12-11). A watch on the row byte during pad movement saw no other writer (2026-12-10). Other writers of the row: UnitEquipPanel_Init (0), sub_140123170 (0xFF on entering state 1100, refocus fixups), message 5 of sub_140197BCC.

## Open questions

? what input_a / input_b carry (the step functions read the direction from them).
