# UnitEquipPanel

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 2904 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Equip & Abilities card of the Status screen (at the Status addon +968): 12 row records, the radio-button menu that reports the pointer, the copy of the request it shows, and the cursor row. Only the members below are known; the size is the cursor's end, not the object's.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="root"></a>+0x20 | root | `void*` | V | The panel's node: UnitEquipPanel_Refresh returns at once when it is 0 and plays ShowEquipSet / HideEquipSet on it. |
| <a id="rows"></a>+0x48 | rows | `uint8[12][56]` | V | Row r at +72 + 56 * r (rows 0..4 equipment: right hand, left hand, head, body, accessory; 5..9 abilities: job command, second command, reaction, support, movement; 10..11 more rows): node +0, icon +8, text +16, image +32, collision part +40, slot-kind icon +48 (its part number at +0xF8 picks the kind's icon) (UnitEquipPanel_BindRows). |
| <a id="description_scroll"></a>+0x578 | description_scroll | `object` | V | The description text's scroller (+1400); the only mouse-wheel use on the card (UIGadgetFFTOVScrollText_HandleScrollInput). |
| <a id="radio_menu"></a>+0x6D0 | radio_menu | `object` | V | UIGadgetFFTORadioButtonMenu (+1744) holding the row nodes in row order (UnitEquipPanel_BindRows). |
| <a id="hovered_row"></a>+0x7E8 | hovered_row | `int32` | V | +2024 = the radio menu's +280: the index of the row under the pointer, -1 when on none (UIGadgetFFTORadioButtonMenu_Event); UnitEquipPanel_StepCursor moves the cursor to it. |
| <a id="request"></a>+0x894 | request | `uint8[704]` | V | +2196: the copy of the request UnitEquipPanel_Refresh shows: item dwords at +172 (16 bytes apart, rows 0..4), ability entries at +252 (88 bytes apart, rows 5..9; id at +64, name key +68, command byte +72), mode byte +692, combat set +693 / +694, left-hand-locked byte +695. |
| <a id="row0_item"></a>+0x940 | row0_item | `int32` | V | +2368: the item id row 0's cell shows (seen live 2026-12-11: 21 with an Iron Sword drawn there, 0 for an empty row). UnitEquipPanel_StepCursor reads it with the hand-layout byte set: the hands' one stop is row 1 when it is 0 or less, else row 0 (corrected 2026-12-11: not -1). |
| <a id="cursor_row"></a>+0xB54 | cursor_row | `uint8` | V | +2900: the cursor row 0..11, 0xFF for none (written by UnitEquipPanel_StepCursor, UnitEquipPanel_Init, sub_140123170, sub_140197BCC message 5; read through sub_1400ED3E8 as the Status addon's +3868). |
| <a id="hand_layout"></a>+0xB55 | hand_layout | `uint8` | V | +2901: the hand-layout byte, copied from request +695 by UnitEquipPanel_Refresh: one weapon is drawn over rows 0 / 1 (row 0 shows item 1 when item 0 is empty, takes the two-hand icon of UIEquipAbilitySlot row 10; row 1's icon and +32 nodes are hidden) and the cursor makes rows 0 and 1 one stop. Seen set 2026-12-11 on a Knight holding an Iron Sword with Doublehand set. |

## Open questions

None recorded.
