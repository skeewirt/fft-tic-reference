# StatusScreen_RefocusEquipRow

- **Address:** `0x14012574C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_RefocusEquipRow(uint8_t *addon)`
- **Callers:** sub_140123170, StatusScreen_EquipInput, sub_140113F40
- **Callees:** GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Focuses the card row the cursor is on again (after a list closes or a state changes).

## Behavior

- V: focuses the node of the row (panel +72 + 56 * row, for rows up to 11) and sets the byte addon +8150 (focus valid).

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md)

## Notes

Read 2026-12-11.

## Open questions

None recorded.
