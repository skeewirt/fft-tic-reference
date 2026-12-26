# Ai_PlanStart

- **Address:** `0x140320920`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_PlanStart(void)`
- **Callers:** Ai_UnitTurnStep
- **Callees:** sub_140321704, sub_14038E07C, sub_14038BC00, sub_14038D65C, Ai_PlanByMode, sub_140320E18

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the plan of the acting unit: resets the plan records, picks the units the plan weighs, scores how close each reachable tile is to them, then plans by the unit's state or by its mode.

## Behavior

- V: eight plan records (g_AiCurrentAction +0x70, then every 32 bytes) and four more (0x1418716D0, 0x1418716F0, 0x141871810, 0x141872EC4) get the worth 0x80010000 and the kind 5.
- V: a unit is a candidate (byte_14187232D + slot) when sub_140321704 and sub_14038E07C both answer 0 for it.
- V: for each tile of the reach set 0 (g_AiReachRows), the near score (0x141871814, written as g_AiCurrentAction + 0x174 + tile) is the sum over the candidates of 10 less their distance in steps, for those 10 steps away or closer.
- V: then sub_14038BC00 (the unit's state); when it plans nothing, a unit whose target is set to stay near (actor +99 & 3 with byte_141872357 & 0x40, or actor +101 & 4 with the target record +4 & 0x40) plans with sub_14038D65C and keeps its target record (16 bytes at 0x141873028); else Ai_PlanByMode by the mode, and with that giving nothing, sub_140320E18.
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).
- V (2026-12-26): the near score is one byte a tile. A candidate adds 10 at most, and that only on its own tile, 9 on the tiles beside it; nothing tests the sum for going past 255.

## State touched

- Calls: [sub_14038BC00](sub_14038BC00.md), [sub_14038D65C](sub_14038D65C.md), [Ai_PlanByMode](Ai_PlanByMode.md), [sub_140320E18](sub_140320E18.md)

## Referenced by

- Called by: [Ai_UnitTurnStep](Ai_UnitTurnStep.md)
- Observed behaviours: [AiPlanningRunsToItsEnd](../behaviors/AiPlanningRunsToItsEnd.md), [AiSumsOverAllUnitsAreNarrow](../behaviors/AiSumsOverAllUnitsAreNarrow.md), [AiTileStorageIsSixteenBySixteen](../behaviors/AiTileStorageIsSixteenBySixteen.md), [HurtAiUnitsRetreat](../behaviors/HurtAiUnitsRetreat.md), [WhichAiUnitsRetreat](../behaviors/WhichAiUnitsRetreat.md)

## Open questions

None recorded.
