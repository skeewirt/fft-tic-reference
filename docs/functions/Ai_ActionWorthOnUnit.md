# Ai_ActionWorthOnUnit

- **Address:** `0x14038B34C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_ActionWorthOnUnit(int slot, int self)`
- **Callers:** Ai_SurveyTargets, sub_1403883C0, Ai_PlanUnitPairs, sub_14038B2F8
- **Callees:** Ai_StatusLastsTurns, AbilityAction_GetRecord, sub_14038E2AC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells the AI whether the action in g_AiCurrentAction is worth trying on unit `slot`: 0 no, 1 yes, 2 the harmful case (I: helping an enemy or hurting an ally).

## Behavior

- V: 0 when the unit will still be Jumping (5) when the action resolves; when it will still have Reflect (38) and the action has hint bit +14 0x40 (the self test only), or Atheist (33) and hint bit +14 0x04 (I: reflectable and faith-based actions); when status 31 will last and the action lacks hint bit +11 0x01.
- V: an action that adds statuses (g_AiCurrentAction +13 bit 0x10): for each of the five status bytes, the action's bits (+8..+12) that the unit does not have (+0x61..+0x65) and is not immune to (the 5 bytes at +0x5C) make it worth it (with exceptions per byte: some statuses only when other conditions hold).
- V: an action that removes statuses (cancel mode): the bits the unit has (+0x61..) and that are not innate (the 5 bytes at +0x57) make it worth it; for statuses 24 and up only when Ai_StatusLastsTurns says they will not wear off before the action resolves.
- V: the turns passed to Ai_StatusLastsTurns are g_AiCurrentAction +1 (also compared with the unit's own ticks to its next turn, from KO counter +7, CT +65 and CT gain +64); I: the ticks until the action resolves. A removable timed status whose countdown is below that number is dropped from the cancel test.
- V: in the cancel test, statuses 34, 36 and 37 are also dropped when sub_14038E2AC(unit) is greater than their countdown byte.
- V: the add test (hint bit +13 0x10) has no wear-off check: a status the unit has is never worth adding again, whatever its countdown.
- V: so only the 40 statuses of the five status bytes enter this test.
- V: when the unit is the acting unit and the action id is below 368, an action whose AbilityAction record +4 has bit 0x01 is not worth it (the id gate at 0x14038B3DD).
- V: the random pass of hint bit +13 0x08 steps the game xorshift state (xmmword_1408E5FC8); it is taken only for abilities 118, 146 and 150, any other action with bit 0x08 is worth 1 (0x14038BA14).
- V: return 2 comes from helping an enemy (flags4 bit 0 on the other side, 0x14038B71D), hurting an ally outside the listed exceptions, hurting an enemy that absorbs the element, and the cases swapped by Undead (flags4 bit 13, 0x14038B5C0 / 0x14038B6FD); Ai_SimulateActionOnTargets then requires the user absent from the results when the self test said 2 and present when it said 1. I: 2 is the harmful case.
- V: the cancel test is +13 bit 0x20 (flags4 bit 5; the decompiler shows it as v8 + 27 with r8 = 5 left by the previous call, 0x14038B461); flags4 bit 2 makes the last fallback worth 1 instead of 0 (0x14038BA8D).
- V: aux flags4 byte 1 bit 5 (copied to g_AiCurrentAction +14) is tested at 0x14038B5C0 / 0x14038B6FD together with the target's +0x61 & 0x10 (Undead) and its side byte to decide worth 2; (g_AiCurrentAction +13 & 3) == 0 with (+13 sign set or +13 & 0x40) returns worth 1 at once.
- V: the add test per status byte (candidates = the action's statuses less the unit's effective ones and its immunities; the switch starts at 0x14038B7CC): byte 0 always counts; Silence and Blindness only on a unit whose survey bytes 0x141872EE4 / 0x141872EE5 say so; Reraise below half HP, Float below 75 percent, Toad on the other side; Regen below half HP, Protect, Shell and 31 below 75 percent, Haste and Slow not on a unit with Stop or Sleep; Faith and Reflect below 75 percent.

## State touched

- Calls: [Ai_StatusLastsTurns](Ai_StatusLastsTurns.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [Ai_PlanActionTargets](Ai_PlanActionTargets.md), [Ai_PlanUnitPairs](Ai_PlanUnitPairs.md), [Ai_SurveyTargets](Ai_SurveyTargets.md)
- Observed behaviours: [AiJudgesEachStatusItWouldGive](../behaviors/AiJudgesEachStatusItWouldGive.md), [AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable](../behaviors/AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable.md)
- Resolves registries: [AbilityAuxFlags4Bits](../registries/AbilityAuxFlags4Bits.md)

## Notes

Name is ours.

## Open questions

None recorded.
