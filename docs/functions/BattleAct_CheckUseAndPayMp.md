# BattleAct_CheckUseAndPayMp

- **Address:** `0x1402828E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAct_CheckUseAndPayMp(void *unit)`
- **Callers:** sub_14028198C, Battle_PreviewUnitAction, BattleAction_ReleaseCharged
- **Callees:** sub_140279370, Unit_GetActionGateState, AbilityAction_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns a small action-mode code for a unit from its command flags and its current ability, special-casing ability 367 and job 93.

## Behavior

- V: the unit command byte at +0x1A1 is looked up in the command table at 0x14067E010 and the result is kept in a register.
- V: it clears a global byte, calls Unit_GetActionGateState on the unit and inspects unit +0x63 bit 2 and unit +0x65 bit 4.
- V: bit 2 of +0x63 with an ability of 0, 0x16F or 0x1D gives one path; otherwise the ability record is fetched.
- V: an ability id of 0x16F (367) is compared directly; this equality is separate from the 368 boundary compare.
- V: a job byte of 0x5D (93) changes the result through the job check that follows.
- V: the returned codes are small values 1, 5, 6, 7 and 8, plus a negative value for an invalid unit.
- V: when the state word at 0x14186AF9C is zero it calls sub_140279370 with 0xFF before the main switch.
- I: the codes select an action prompt or cursor mode, because the callers are the preview and commit paths.
- ?: the meaning of each code; only the values are read, not the consumer switch.
- V (2026-11-10): the unit is the argument; the command byte is +0x1A1 and the ability word the signed word at +0x1A2; the answer is, in order: a unit with mask 0x04 at +0x65 or a non-zero Unit_GetActionGateState answer returns that answer + 6 (7 for the +0x65 case); a Toad unit (+0x63 mask 0x02) returns 5 unless the ability is 0, 367 or 29 (a command kind of 10 returns 5 whatever the ability); an ability above 0x16F skips everything below and returns 0.
- V: for an ability up to 0x16F with command kind 0 or 6: the action row's flag byte +5 mask 0x20 together with the unit's +0x62 mask 0x08 returns 2.
- V: for command kind 0 only, and a unit whose job byte is not 93: the MP cost is action-row byte +13, halved when unit +0x99 has bit 7; it is stored in the byte at 0x1407B078E; a unit MP (+0x34) below the cost returns 3; otherwise the cost is subtracted unless the simulate mode (g_BattleSimulating) is 2; then it returns 0.
- V: so an ability id above 0x16F is never checked and never pays MP; see AbilityAboveStockBoundaryHasNoMpCheckOrCost. The preview twin is sub_14030B1A0 (it stores the cost without paying). The 367 equality is at 0x140282960.
- V: the id bound is a 16-bit compare of the ability id with ax = 0x16F, then a jump past the MP block when above (ax also serves the Toad test's 367 just before).
- V: its three callers: sub_14028198C (a unit's action as it is carried out; also the AI's action simulation, Ai_SimulateActionOnTargets), Battle_PreviewUnitAction (twice; a non-zero answer drops the reaction) and BattleAction_ReleaseCharged (a non-zero answer drops the pending reaction).
- V: sub_140206344 (the caller's result handler: the failure-bit masks are in it, not in this function) handles sub_14028198C's answer: 0 starts the action (battle state 41); 1, 2 and 3 set the failure bits 0x8000000, 0x10000000, 0x20000000 of the scene object's word +472 and show a message banner (class 1, subtype 27, id 3973); any other non-zero answer ends the action with no banner.
- V: the cost is read at 0x1402829AC, halved by the jge at 0x1402829B7, stored as a byte in g_AbilityMpCost at 0x1402829BC, compared with the unit's MP word (+0x34) and subtracted as 16-bit words (0x1402829C6..0x1402829DE).
- V (2026-12-27): the call with 0xFF at g_BattleStateGate 0 is Unit_SetChargeStateBits(unit, -1): it ends the state Readying of an action that is carried out (a performing unit instead has its charge loaded again).
- V (2026-12-27): only commands of kind 0 pay MP; a ridden unit (+0x1B4 bit 0x40) is refused by Unit_GetActionGateState's answer 1, returned as 7.

## State touched

- Calls: [Unit_GetActionGateState](Unit_GetActionGateState.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)
- Reads: [g_CommandKind](../globals/g_CommandKind.md), [UnitWorkRecord.action_command](../structs/UnitWorkRecord.md#action_command), [UnitWorkRecord.action_ability](../structs/UnitWorkRecord.md#action_ability), [UnitWorkRecord.passive_bits_halve_mp](../structs/UnitWorkRecord.md#passive_bits_halve_mp)
- Writes: [g_AbilityMpCost](../globals/g_AbilityMpCost.md)

## Referenced by

- Appears in flows: [AbilityLifecycle](../flows/AbilityLifecycle.md)
- Called by: [BattleAct_BeginAction](BattleAct_BeginAction.md), [BattleAction_ReleaseCharged](BattleAction_ReleaseCharged.md), [Battle_PreviewUnitAction](Battle_PreviewUnitAction.md)
- Observed behaviours: [AbilityAboveStockBoundaryHasNoMpCheckOrCost](../behaviors/AbilityAboveStockBoundaryHasNoMpCheckOrCost.md), [HalfOfMpHalvesInSixPlaces](../behaviors/HalfOfMpHalvesInSixPlaces.md), [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md)
- Reads tables: [CommandKind](../tables/CommandKind.md)

## Notes

Named 2026-12-10 (before: sub_1402828E4; the name is ours).

Whole function read (277 bytes). The 367 comparison is the special case the ability-width study lists.

## Open questions

None recorded.
