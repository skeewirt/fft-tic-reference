# Ai_UnitTurnStep

- **Address:** `0x14031F130`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_UnitTurnStep(int slot, AiDecision *out)`
- **Callers:** sub_14020AD64
- **Callees:** Battle_AITurnPrepare, Ai_SurveyTargets, sub_14031F92C, sub_14031F68C, sub_14031F794, Ai_PlanStart, sub_14031F464, Mem_CopyChecked

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Decides an AI-controlled unit's turn and writes the chosen move and action. It is written to work in steps over several frames; in this version one call does it all.

## Behavior

- V: a resumable state machine (stage byte byte_14187257C): Battle_AITurnPrepare, then Ai_SurveyTargets, then the move pass sub_14031F92C and sub_14031F68C / sub_14031F794, then the planner Ai_PlanStart; a stage that is not finished returns -1 and is resumed on the next call.
- V (2026-12-26): no stage of this version stops half way (behaviour AiPlanningRunsToItsEnd), so every trial of a turn runs inside one call, in one frame.
- V (2026-12-26): it answers 2 (no action) at once when the unit itself, or any unit whose record is in use (+1 is not 0xFF), has an AI number (g_AiUnitNumber) of 16 or more (0x14031F1BC, 0x14031F1D9): the AI plays with 16 units in use at the most, though there are 21 records.
- V: before the first stage it sets g_BattleSimulating (0x14186AF80) to 1 and saves the 32-byte state at xmmword_14186AFA0; when the planner is done it clears the flag and puts the state back.
- V (2026-12-27): when it plans: the low byte of dword_141872EC4 is 0xFF once a plan is made (0x14031F2E8) and 0 before (Battle_CommandTask and three other places store 0x80010000, the battle's AI setup sub_1403166C0 a 0). It looks again only when that byte is not 0xFF or the unit's +0x1B9 or +0x1BA differs from the copies kept at the last look (byte_14187306A, byte_141873069), and then plans anew only when the byte is 0 or the unit has acted; otherwise the kept plan (0x141872EAC the tile, 0x141872EB0 the action) is written out once more.
- V: the result: out +0 = 0 with the target tile (x, y, layer) at +4 / +6 / +8, or 1 with a copied action block, or 2 (no action); the chosen tile is also written to the acting unit +79 / +80 / +81 bit 7.

## State touched

- Calls: [Battle_AITurnPrepare](Battle_AITurnPrepare.md), [Ai_SurveyTargets](Ai_SurveyTargets.md), [Ai_PlanStart](Ai_PlanStart.md), [Mem_CopyChecked](Mem_CopyChecked.md)

## Referenced by

- Observed behaviours: [AiEvasiveStanceReadsTheSupportWord](../behaviors/AiEvasiveStanceReadsTheSupportWord.md), [AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable](../behaviors/AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable.md), [AiPlanningRunsToItsEnd](../behaviors/AiPlanningRunsToItsEnd.md), [TheAiHandlesSixteenUnitsOnTheField](../behaviors/TheAiHandlesSixteenUnitsOnTheField.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

Name is ours.

## Open questions

? the planner Ai_PlanStart and its candidate loop (sub_14038BC00, Ai_PlanByMode) are not read yet.
