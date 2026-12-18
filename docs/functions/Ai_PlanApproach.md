# Ai_PlanApproach

- **Address:** `0x140320F2C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_PlanApproach(void)`
- **Callers:** sub_140320E18
- **Callees:** Ai_FillDistances, Ai_ReachWithinDistance, Ai_ReachChosenOnly, Ai_WeighReachTiles, Ai_ChooseReachTile, Ai_PickMoveTileKeepingRange, sub_14038A3BC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The step toward the target record: the distance of each tile from it, whether the unit can reach it this turn, the tiles it may stand on, their worth, the best one.

## Behavior

- V: distances by Ai_FillDistances (tiles where a crystal lies count 1 when the record asks to take crystals, +7 & 3, and the unit may); a record that names the acting unit or a unit whose profile says so (+15 & 0x10) leaves them 0.
- V: within reach (the distance from the unit's tile at most its Move, or the record's ranges +14 / +15 for a unit target, or +6 & 8): when the record wants the unit's own tile (+4 & 0x20) and nobody else stands there, that tile is chosen; else the reach set 1 is the tiles within the distance plus Move. Out of reach: the tiles one step closer.
- V: then the worth of every tile of reach set 1 (Ai_WeighReachTiles) and the best one: within reach the lowest worth; else the lowest within the keeping distance, which a computer unit halves when the generator's draw is a multiple of 7, then the nearest.
- V: reach set 2 = set 1 differing from set 0; the plan of step 0 is step 1's, or the tile that keeps the range (Ai_PickMoveTileKeepingRange).
- V: keeps its working values in dword_143D1AD30..40 (the distance, the reach, the outcome).
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).

## State touched

- Calls: [Ai_FillDistances](Ai_FillDistances.md), [Ai_ReachWithinDistance](Ai_ReachWithinDistance.md), [Ai_ReachChosenOnly](Ai_ReachChosenOnly.md), [Ai_WeighReachTiles](Ai_WeighReachTiles.md), [Ai_ChooseReachTile](Ai_ChooseReachTile.md), [Ai_PickMoveTileKeepingRange](Ai_PickMoveTileKeepingRange.md)

## Referenced by

- Called by: [sub_140320E18](sub_140320E18.md)
- Observed behaviours: [BattleAndAiShareOneGenerator](../behaviors/BattleAndAiShareOneGenerator.md)

## Open questions

None recorded.
