# BattleCommandUi_SetEntry

- **Address:** `0x1400E4BDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t BattleCommandUi_SetEntry(void *unused, int row, int token, int flags)`
- **Callers:** BattleMenu_BuildAbilityCommands, BattleCommand_BuildUnitList
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores one row of the Abilities menu (its name token and its flags) in the Enhanced command screen; rows past 3 are dropped.

## Behavior

- V: when the battle menu-windows agent (g_CharaRenderMgr +16 +64) is up and its command addon (+72) exists, stores the token at addon + 164 + 8 x row and the flags at addon + 168 + 8 x row, only for row < 4.
- V: the screen code never reads the flags (+168 + 8 x row): no greyed look comes from them.
- V (seen live 2026-12-09): a fifth command (row 4) was listed by the game but never stored, so the screen had nothing to draw for it.

## Referenced by

- Called by: [BattleMenu_BuildAbilityCommands](BattleMenu_BuildAbilityCommands.md)

## Notes

Was sub_1400E4BDC.

## Open questions

None recorded.
