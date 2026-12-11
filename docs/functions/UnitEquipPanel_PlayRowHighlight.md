# UnitEquipPanel_PlayRowHighlight

- **Address:** `0x140296158`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitEquipPanel_PlayRowHighlight(uint8_t *panel, uint8_t row)`
- **Callers:** UnitEquipPanel_SetFocus, sub_1403358FC, sub_140123170
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the highlight state of one card row and stops the others.

## Behavior

- V: the states are named by row: RHand, LHand, Head, Body, Accessory, ActionMain, ActionSub, Reaction, Support, Move, Hand2 (rows 0..10); row 11 has none.

## Referenced by

- Called by: [UnitEquipPanel_SetFocus](UnitEquipPanel_SetFocus.md)

## Notes

Read 2026-12-11.

## Open questions

None recorded.
