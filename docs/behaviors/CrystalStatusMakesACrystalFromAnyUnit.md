# CrystalStatusMakesACrystalFromAnyUnit

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_StatusResolve](../functions/Battle_StatusResolve.md), [Battle_StatusApply](../functions/Battle_StatusApply.md), [BattleUnit_SetStatusVisual](../functions/BattleUnit_SetStatusVisual.md), [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md), [Battle_ApplyCasterResult](../functions/Battle_ApplyCasterResult.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Crystal (status 1) applied through the game's status path (a pending add, Battle_StatusResolve) turns the unit into a crystal at once, KO'd or not: the crystal is drawn, other units can step on it, and the pickup works.

## Behavior

- V (code): the game's own transform queues Crystal (+0x1BE+29 = 0x40) or Chest (+0x1BE+30 = 0x01) at a KO'd unit's turn start (BTurn_OnTurnStartStatus) and Battle_TurnStep applies it with Battle_ApplyActionResult, whose first test sends a KO'd unit with Crystal or Chest pending straight to Battle_StatusResolve(slot, 0).
- V (seen live 2026-12-06): Crystal put in the pending add of a unit that was not KO'd (through the caster's result block, applied by Battle_ApplyCasterResult) left the status byte +0x61 = 0x40 and the HP as it was, drew a crystal on the unit's tile, and the next unit that moved there got 'Move to this tile and obtain the crystal?' and the crystal window (Restore HP & MP; it restored that unit's HP); no freeze.
- V (seen live 2026-12-06): Crystal on Ramza this way ended the battle at once (Game Over), as his KO countdown running out does.
- V (seen live 2026-11-11, an earlier test): writing the Crystal bit into +0x61 directly, without the status path, left no crystal object, and the pickup froze the game in sub_14020435C: the crystal's scene state comes from the status path (BattleUnit_SetStatusVisual), not from the bit.

## Open questions

? whether a crystal made this way keeps the abilities a pickup can learn (the test unit's abilities were none the picker could learn); ? Chest the same way.
