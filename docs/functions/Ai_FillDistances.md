# Ai_FillDistances

- **Address:** `0x14038DE94`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_FillDistances(const uint8_t *tile)`
- **Callers:** Ai_PlanApproach, Ai_PlanKeepRange, sub_14038BC00, sub_14038D65C
- **Callees:** sub_14027E5D4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the AI's distance per tile (0x141871A54) from a tile: steps, or the difference of the range marks spread from it.

## Behavior

- V: steps (|dx| + |dy|) when the unit is set to count so (actor +436 not negative and +157 & 0xC); else sub_14027E5D4 spreads the range marks from the tile and the distance is the mark there less the mark of each tile.
- V: only rows that hold a tile of reach set 0 are written (every tile of them).
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).

## Referenced by

- Called by: [Ai_PlanApproach](Ai_PlanApproach.md), [Ai_PlanKeepRange](Ai_PlanKeepRange.md)
- Observed behaviours: [AiTileStorageIsSixteenBySixteen](../behaviors/AiTileStorageIsSixteenBySixteen.md)

## Open questions

None recorded.
