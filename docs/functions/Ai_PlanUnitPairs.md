# Ai_PlanUnitPairs

- **Address:** `0x140388ABC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_PlanUnitPairs(void)`
- **Callers:** Ai_PlanActionTargets
- **Callees:** Ai_TryTargetTile, RangeOverlay_BuildRowMasks, Ai_TileAllowsChosenAction, Ai_ActionWorthOnUnit, Ai_StatusLastsTurns, sub_14038BB1C, sub_140388E54, sub_1403218BC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

For an action that moves its target: tries the tile on the far side of each unit from each other candidate, where the acting unit can stand.

## Behavior

- V: the first unit of a pair: not the acting unit, its profile without +15 & 0x10, Ai_StatusLastsTurns over status 38 and sub_14038BB1C answering 0, and with the profile's +15 & 0x20 a CT count to its turn no shorter than the action's. Its range overlay of distance 1 becomes the work set.
- V: the second: a candidate, neither the acting unit nor the first, sub_14038BB1C 0, and Ai_ActionWorthOnUnit 1.
- V: the tile tried is 2 x the first's place less the second's, when on the map and in the step's reach set, on level 0 then 1; each such tile is tried standing there and from the unit's own tile (Ai_TryTargetTile).
- V: cursors byte_1418724F1 (first), byte_1418724F2 (second), byte_1418724F3 (level); byte_141872580 which of the two tries comes next.
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).

## State touched

- Calls: [Ai_TryTargetTile](Ai_TryTargetTile.md), [RangeOverlay_BuildRowMasks](RangeOverlay_BuildRowMasks.md), [Ai_TileAllowsChosenAction](Ai_TileAllowsChosenAction.md), [Ai_ActionWorthOnUnit](Ai_ActionWorthOnUnit.md), [Ai_StatusLastsTurns](Ai_StatusLastsTurns.md)

## Referenced by

- Called by: [Ai_PlanActionTargets](Ai_PlanActionTargets.md)

## Open questions

None recorded.
