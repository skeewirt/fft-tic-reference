# Ai_SearchTargetTiles

- **Address:** `0x140389160`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_SearchTargetTiles(void)`
- **Callers:** Ai_PlanActionTargets
- **Callees:** Ai_TryTargetTile, Ai_TakeLowestTargetTile, sub_140389554, sub_140388E54

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resumable search of the tiles an AI action may be aimed at: either every candidate tile or a scored shortlist.

## Behavior

- V: its state byte is byte_141872581.
- V: when the command entry has flag 0x04 (entry +16 & 4; Ai_BuildUnitProfile sets it for flags4 bits 18..21) it walks every candidate tile: two height layers x rows x columns (0x14038920B).
- V: otherwise byte_1418724F5 = 1 and only the shortlist that Ai_TakeLowestTargetTile scores is tried.
- V (2026-12-26): the tiles left in the two sets it works through are counted in bytes, 0x14187235B and 0x14187235C (both filled by Ai_BuildTargetTileMasks; Ai_TryTargetTile and Ai_TakeLowestTargetTile take one off).

## State touched

- Calls: [Ai_TryTargetTile](Ai_TryTargetTile.md), [Ai_TakeLowestTargetTile](Ai_TakeLowestTargetTile.md)

## Referenced by

- Called by: [Ai_PlanActionTargets](Ai_PlanActionTargets.md)

## Notes

Name is ours.

## Open questions

None recorded.
