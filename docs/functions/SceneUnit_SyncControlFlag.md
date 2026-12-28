# SceneUnit_SyncControlFlag

- **Address:** `0x140202800`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_SyncControlFlag(SceneObject *obj)`
- **Callers:** Battle_CommandTask, Deployment_Start, sub_140202864, sub_1402028D8, sub_14020A7F0
- **Callees:** SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a battle unit's control byte (+5: team and player control) into its scene object (+340), clearing the player-control bit while the unit's +0x1EC is set.

## Behavior

- V: obj +340 = unit (obj +328) byte +5; when the unit's byte +0x1EC (492) is non-zero, bit 3 (0x08) of the copy is cleared.
- V: when obj +300 has bit 0 or 1 set, the same is done for the scene object of slot obj +320 (SceneObject_FindBySlot).
- V: the copy's bit 3 is what BattleState_AllowsMouseSelect (GameModeTypes mouse_select 2) and TurnPanel_SetUnitPanel (GameModeTypes turn_panel_mode 2, 3, 6, 8) test.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [BattleTurn_ReturnToMenu](BattleTurn_ReturnToMenu.md), [Deployment_Start](Deployment_Start.md)
- Observed behaviours: [UnitPlayerControlBit](../behaviors/UnitPlayerControlBit.md)

## Notes

Name is ours (was sub_140202800).

## Open questions

? what sets unit +0x1EC non-zero (UnitWork_BuildFromSave, Unit_BuildFromRecord and UnitWork_BuildPreview set it to 0).
