# Ai_SimulateActionOnTargets

- **Address:** `0x14038ABA4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_SimulateActionOnTargets(uint8_t *request, int nested)`
- **Callers:** sub_14038AB28 (and itself, nested)
- **Callees:** BattleAct_BuildResult, Battle_ApplyActionResult, BattleAction_ReleaseCharged, Ai_LeavesUnitOut, sub_14030C1C4, BattleAct_BeginAction, sub_1402829FC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Simulates the current AI action on the units it would hit and scores the result by side.

## Behavior

- V: each unit the action works on counts +0 (right side) / -1 (wrong side), or +3 / -4 when flags4 bit 3 (g_AiCurrentAction +13 & 0x08) is set (0x14038AC0C).
- V: the side test uses flags4 bits 0 / 1 (helps / hurts) against the target's side byte in g_AiUnitProfiles (0x14038ACC5 / 0x14038ACFD).
- V: when g_AiCurrentAction +14 is negative (flags4 bit 15, no target choice) the target filters are skipped (0x14038AC87).
- V: at the end the self test is checked: worth-on-self 1 (byte_1418724F4) requires the user among the results, worth 2 requires it absent; the outcome is kept in byte_1418724F6.
- V: the ability id is the request's word 1. For each target of BattleAct_BuildResult with HP above 0 (skipping units whose word at +490 is 0 or less, 0x14038AC71) it applies Battle_ApplyActionResult to a preview copy and adds the score to the high half of dword_1418716D0; it also updates byte_14187235A and word_141872358.
- V: at the top level (nested = 0) it releases the charged actions (BattleAction_ReleaseCharged) and calls itself with nested = 1 for each unit they return.
- V (2026-12-21): it repeats BattleAct_BuildResult and the applying (then Battle_ApplyCasterResult) while the summary's byte +24 says another strike follows, so the AI counts every strike of an attack with two weapons.
- V (2026-12-26): it walks the summary's targets up to the byte 0xFF and not by the count. With exactly 16 targets no 0xFF follows: the walk goes on into the summary's byte +0x12 and the bytes after it, and applies the results of the units they name (0 = the unit in record 0) once more.

## State touched

- Calls: [BattleAct_BuildResult](BattleAct_BuildResult.md), [Battle_ApplyActionResult](Battle_ApplyActionResult.md), [BattleAction_ReleaseCharged](BattleAction_ReleaseCharged.md), [Ai_LeavesUnitOut](Ai_LeavesUnitOut.md), [BattleAct_BeginAction](BattleAct_BeginAction.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_AiCurrentAction](../globals/g_AiCurrentAction.md), [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md), [g_AiSelfWorth](../globals/g_AiSelfWorth.md), [ActionResultSummary.targets](../structs/ActionResultSummary.md#targets)
- Writes: [g_AiSelfWorthFits](../globals/g_AiSelfWorthFits.md)

## Referenced by

- Called by: [Ai_TrialApplyAction](Ai_TrialApplyAction.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md), [AiAimsAreasFromTheRadius](../behaviors/AiAimsAreasFromTheRadius.md), [AiLeavesOutHiddenUnits](../behaviors/AiLeavesOutHiddenUnits.md), [AnActionAppliesToAtMostSixteenTargets](../behaviors/AnActionAppliesToAtMostSixteenTargets.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Notes

Name is ours.

## Open questions

? the exact meaning of the request block's fields beyond the target.
