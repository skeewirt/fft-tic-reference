# BattleUnit_GetControlKind

- **Address:** `0x1400FC904`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char BattleUnit_GetControlKind(void *unused, int slot)`
- **Callers:** UnitCard_FillBattleValues, sub_1402C1310, sub_1402C19EC
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells the menus who plays a battle unit: the player, the other side, a guest, or the player's unit under an Auto-battle order.

## Behavior

- V: 3 when the unit's order byte (+0x1EC) is above 10; else 0 when +0x1EE has bit 0x08 (the player gives the unit's commands); else 1 when the side bits 0x30 of +0x1EE are not 0; else 2.
- I: the orders above 10 are the ones the Auto-battle menu gives.
- V: the first argument is not read.

## State touched

- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Referenced by

- Called by: [UnitCard_FillBattleValues](UnitCard_FillBattleValues.md)

## Notes

Source: exe code read 2026-12-26. Read whole; it also clears a 512-byte buffer on its stack that nothing uses.

## Open questions

None recorded.
