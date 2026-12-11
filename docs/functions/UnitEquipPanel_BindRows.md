# UnitEquipPanel_BindRows

- **Address:** `0x140294A44`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitEquipPanel_BindRows(uint8_t *panel)`
- **Callers:** the Status screen build
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the card's 12 row nodes by name and records each row's parts; registers every row with the panel's radio-button menu (UIGadgetFFTORadioButtonMenu_Event reports a pointer on it).

## Behavior

- V: row nodes are named ButtonEquipSet plus RHand, LHand, Head, Body, Accessory, ActionMain, ActionSub, Reaction, Support, Move and 2Hand (rows 0..10); row 11 reuses the previous name, so it finds the 2Hand node again.
- V: per row at panel +72 + 56 * row: the node (+0), icon (+8), text (+16), image (+32), the first kind-13 part (collision, +40) and the slot-kind icon (+48).
- V: the slot-kind icon takes the part number of UITable_GetRowByKey(62, row) (UIEquipAbilitySlot).
- V: each row whose node exists is added to the radio-button menu at +1744 in row order, so the menu's index of a row is its row only while every row node exists.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Notes

Read 2026-12-11. Seen live: writing another part number into a row icon node (+0xF8) shows that slot kind icon at once.

## Open questions

None recorded.
