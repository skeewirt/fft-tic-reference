# UnitPlayerControlBit

- **Kind:** observed behaviour
- **Scope:** engine (battle unit byte +5)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneUnit_SyncControlFlag](../functions/SceneUnit_SyncControlFlag.md), [Battle_StatusApply](../functions/Battle_StatusApply.md), [BattleState_AllowsMouseSelect](../functions/BattleState_AllowsMouseSelect.md), [GameModeTypes](../tables/GameModeTypes.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Bit 3 (0x08) of a battle unit's byte +5 marks a unit the player controls; the battle UI tests it through the unit's scene object copy (+340), which SceneUnit_SyncControlFlag makes.

## Behavior

- V (seen live 2026-12-05, random battle): Ramza's byte +5 = 0x0B (bit 3 set, team 0); the enemies' 0x50 and 0x90 (bit 3 clear, team 1).
- V (Battle_StatusApply, status 9 Traitor): the unit takes the attacker's team bits, its +0x1EC word is cleared and bit 3 of +5 is cleared: the unit stops being player-controlled.
- V: SceneUnit_SyncControlFlag copies byte +5 to the scene object +340 and clears bit 3 there while the unit's +0x1EC is non-zero.
- V: GameModeTypes mouse_select 2 allows the mouse only while the acting unit has the bit; turn_panel_mode 2 / 3 / 6 / 8 test it.

## Open questions

? the bit on a guest (team 0, acts on its own) was not read; ? what sets unit +0x1EC non-zero.
