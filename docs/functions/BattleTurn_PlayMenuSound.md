# BattleTurn_PlayMenuSound

- **Address:** `0x1402035A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `_DWORD *BattleTurn_PlayMenuSound(void)`
- **Callers:** sub_14020A18C, sub_140210AF0
- **Callees:** Battle_FindUnitNodeAt, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The sound of a command menu that opens on the unit under the cursor.

## Behavior

- V: only when the unit under the tile cursor is the selected one and the player's (scene unit +340 bit 3), and dword_140D3A840 is 0.
- V: sound 158, or 244 when the dword at g_BattleControl +693664 is 2, none when it is 1; the dword is then 0.

## State touched

- Calls: [Battle_FindUnitNodeAt](Battle_FindUnitNodeAt.md), [sub_1400F4BCC](sub_1400F4BCC.md)

## Notes

Was sub_1402035A8.

## Open questions

None recorded.
