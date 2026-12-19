# Ai_PlanUnitOrTileTargets

- **Address:** `0x140388754`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Ai_PlanUnitOrTileTargets(void)`
- **Callers:** Ai_PlanActionTargets
- **Callees:** AbilityAction_GetRecord, RangeOverlay_BuildRowMasks, Ai_TryTargetTile, sub_140321838, sub_1403218BC, sub_1403888D8, sub_140388E54

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tries an action first as aimed at the acting unit (unit mode), then over the tiles of its range (tile mode).

## Behavior

- V: with flags4 bit 12 (unit or tile) and action record +3 bit 0 clear, a mode-6 pass on the acting unit runs first (sub_140321838).
- V: then the tile passes (mode 5) over the rows RangeOverlay_BuildRowMasks builds; with flags4 bit 21 (straight lines) that builder keeps only the tiles on the centre tile's row or column.
- V: it also reads flags4 bit 15 (+15 sign) for the self path.

## State touched

- Calls: [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [RangeOverlay_BuildRowMasks](RangeOverlay_BuildRowMasks.md), [Ai_TryTargetTile](Ai_TryTargetTile.md)

## Referenced by

- Called by: [Ai_PlanActionTargets](Ai_PlanActionTargets.md)
- Observed behaviours: [AiAimsAreasFromTheRadius](../behaviors/AiAimsAreasFromTheRadius.md)

## Notes

Name is ours.

## Open questions

None recorded.
