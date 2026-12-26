# g_AiUnitProfiles

- **Kind:** global
- **Address:** `0x141872ED8`
- **Type:** `battle`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

21 x 16 bytes, one per battle unit index: the AI profile Ai_BuildUnitProfile builds (+0..+2 a tile from the battle entry, +4..+8 the entry's order bytes, +9 / +10 highest and lowest of an action byte, +11..+13 three counts over the unit's actions in quarters); read by the AI turn code (Battle_AITurnPrepare, Battle_AITurnRun, Ai_SurveyTargets, Ai_ActionWorthOnUnit and others)

## Referenced by

- Observed behaviours: [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)
- Read by: [Ai_CanRemoveStatus](../functions/Ai_CanRemoveStatus.md), [Ai_LeavesUnitOut](../functions/Ai_LeavesUnitOut.md), [Ai_PickMoveTileKeepingRange](../functions/Ai_PickMoveTileKeepingRange.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md), [Ai_TicksToUnitTurn](../functions/Ai_TicksToUnitTurn.md)
- Written by: [Ai_BuildUnitProfile](../functions/Ai_BuildUnitProfile.md)

## Open questions

None recorded.
