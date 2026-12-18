# Ai_WeighReachTiles

- **Address:** `0x14038E120`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_WeighReachTiles(void)`
- **Callers:** Ai_PlanApproach, sub_14038BC00, sub_14038CA28, sub_14038CEC4, sub_14038D65C
- **Callees:** Battle_AITurnRun, sub_140388E54

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Weighs every tile of the step's reach set: puts the plan there and runs the turn engine on it.

## Behavior

- V: for each tile (scan order) g_AiTargetTile is the tile, sub_140388E54 notes who stands there, Battle_AITurnRun plays the turn out; the tile's plan worth (0x141871C94, written as g_AiCurrentAction + 0x5F4 + 2 x tile) is minus the score it leaves (the word at 0x1418716D2).
- V: the acting unit's tile is put back after.
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).

## State touched

- Calls: [Battle_AITurnRun](Battle_AITurnRun.md)

## Referenced by

- Called by: [Ai_PlanApproach](Ai_PlanApproach.md), [sub_14038CA28](sub_14038CA28.md), [sub_14038CEC4](sub_14038CEC4.md)
- Observed behaviours: [AiTileStorageIsSixteenBySixteen](../behaviors/AiTileStorageIsSixteenBySixteen.md)

## Open questions

None recorded.
