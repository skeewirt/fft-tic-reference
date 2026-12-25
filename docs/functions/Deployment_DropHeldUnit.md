# Deployment_DropHeldUnit

- **Address:** `0x1401F128C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Deployment_DropHeldUnit(void *state)`
- **Callers:** Deployment_HandleInput
- **Callees:** Deployment_AreaUnderCursor, Announce_RaiseWithBattleArgs, Unit_SetTile, BattleAnim_StartMotion, SceneObject_FindAtTile, Deployment_CheckMove, SceneUnit_SwapPlaces

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends the move of a placed unit on the deployment screen.

## Behavior

- V: calls SceneUnit_SwapPlaces when a unit stands on the target tile, else sets the unit's tile and the cell's facing.
- V: a move Deployment_CheckMove refuses puts the unit back and shows notice 123 (answer -1) or 122 (-2); off the deployment cells notice 110.

## State touched

- Calls: [Deployment_AreaUnderCursor](Deployment_AreaUnderCursor.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [Unit_SetTile](Unit_SetTile.md), [BattleAnim_StartMotion](BattleAnim_StartMotion.md), [SceneObject_FindAtTile](SceneObject_FindAtTile.md), [Deployment_CheckMove](Deployment_CheckMove.md), [SceneUnit_SwapPlaces](SceneUnit_SwapPlaces.md)

## Referenced by

- Called by: [Deployment_HandleInput](Deployment_HandleInput.md)

## Open questions

None recorded.
