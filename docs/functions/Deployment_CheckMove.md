# Deployment_CheckMove

- **Address:** `0x1401F5078`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Deployment_CheckMove(void *state)`
- **Callers:** Deployment_DropHeldUnit
- **Callees:** Deployment_AreaOfPlacedUnit, SceneObject_FindAtTile, SceneVar_Read, Deployment_SelectArea, Deployment_CountUnitsInArea, BattleMsg_SetKind1

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether the held unit may go to the tile under the cursor.

## Behavior

- V: 1 yes (a free cell, or a swap); -1 party record 0 would leave its group while event variable 511 is set; -2 the group is full (its count goes to the message argument); 0 nothing is held, the tile is no deployment cell, or the unit there is not a placed one.

## State touched

- Calls: [Deployment_AreaOfPlacedUnit](Deployment_AreaOfPlacedUnit.md), [SceneObject_FindAtTile](SceneObject_FindAtTile.md), [SceneVar_Read](SceneVar_Read.md), [Deployment_SelectArea](Deployment_SelectArea.md), [Deployment_CountUnitsInArea](Deployment_CountUnitsInArea.md), [BattleMsg_SetKind1](BattleMsg_SetKind1.md)

## Referenced by

- Called by: [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md)

## Open questions

None recorded.
