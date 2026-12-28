# BattleAct_BuildResult

- **Address:** `0x140281CE8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAct_BuildResult(uint8 unit, uint8 *result)`
- **Callers:** BattleAct_Step, Ai_SimulateActionOnTargets
- **Callees:** BattleAction_GetRangeInfo, Battle_BuildTargetList, Battle_ResolveAction, Action_SetWeaponItem, sub_140281A64, sub_14030A410

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves the unit's queued action against its targets and fills the scene object's result record (obj +0x1A8): target list, flags and the effect word +0x14 the presentation is keyed by.

## Behavior

- V: the target scan (BattleAction_GetRangeInfo marks the tiles, Battle_BuildTargetList lists the units on them), then Battle_ResolveAction once per target; result +1 = target count, +2.. = targets.
- V: the effect word +0x14 (obj +0x1BC) = the queued action's ability word (unit +0x1A2, read at 0x14028211B and 0x140282185), or WORD4 of the formula state (a weapon spell, < 256) with +0x17 = 1, or 0 when byte_1407B078C is set.
- V: when xmmword_1407B0790's low byte is set (not negative, no weapon spell) it writes the sentinel 512 with +0x17 = 1 and +0x12 = 1 (0x1402821DD).
- V: rejects actor slots >= 21; resets the actor's own result record at record[actor] +0x1BE (sub_14030A410 at 0x140281D80) and the caster's result record g_CasterResultBlock (0x140281D9C).
- V: builds a list of up to 21 target slots, 0xFF filled (not a mask): sub_140281A64 when dword_14186AF9C is set and it answers non-zero, else Battle_BuildTargetList (sub_140282754), which lists the units on the marked tiles in record order, or by distance from the actor when dword_1411A7024 is not 0.
- V: loops j = 0..20 and calls Battle_ResolveAction at 0x140281F0D for each list byte != 0xFF; the summary holds the actor slot at +0, the target count at +1, the target list at +2, the ability id at +20, result flags at +18 / +24 and the hit count at +26. Only the first 16 list bytes are copied to it (behaviour AnActionAppliesToAtMostSixteenTargets).
- V: returns 1 when nothing was hit, 0 when at least one target was resolved, -1 on bad input.
- V (2026-12-06): after the target loop it points g_BattleCasterResult at g_CasterResultBlock and writes the caster's own effects there: a request of type 18 (request byte +1) by a unit with Invisibility applied (+0x1F1 bit 0x10) gets hit 1, flag +39 |= 8 and status 19 in the remove set (+36 |= 0x10), so acting ends the user's Invisibility; a request whose command kind (g_CommandKind[type]) is 7, by a unit of job other than 93, gets hit 1, word +0x12 = 8 and byte +39 = 1 (unless targets were hit and the word already had 0x1000 without 0x08); with at least one target, ability 220 sets an HP damage of max HP / 5 on the caster and ability 357 one of max HP x 3 / 10 (hit 1, byte +39 = 0x80, word +6).
- V (2026-12-21): one call is one strike. At its end it adds 1 to the strike index (0x1407B0763) and writes summary +24 = 1 while the index is below the strike count (0x1407B0762), so a caller repeats the call until +24 is 0; an attack of two weapons takes two calls (seen: a Counter strike by a unit with two weapons dealt 24, then 4). Byte +25 is the index of the strike just built.
- V (2026-12-24): a second ability (the word at 0x1407B0768) takes two calls. While the word at 0x1407B076A is not 0 the ability still waits: +0x14 keeps the first action's word, +0x1A = the waiting ability, +0x18 = 1 (another call follows). The next call resolves it on the unit named at 0x1407B0792, writes its number to both +0x14 and +0x1A (0x14028218E, 0x140282199) and +0x17 = 1. BattleAct_Step compares the two words, so an effect is played for the second call only.
- V (2026-12-24, seen live): the effect word is taken as it is: 512 to 548 select the event effects 450 to 486 (g_EffectNumberPseudo). In an action, word 514 (effect 459) left the battle in state 45 for good; word 513 (effect 458) ended by itself.
- V (2026-12-06): the summary's target list is 16 bytes (+2..+17, 0xFF after the last), the first 16 entries of that list; byte +1 is the count of them, so it is never above 16.
- V (2026-12-06, seen live): Battle_ApplyCasterResult applies g_CasterResultBlock to the caster at the action's end (BattleAct_EndStep), after every target's result, so what the block holds lands on the caster with its labels; the AI's simulation (Ai_SimulateActionOnTargets) applies it after each build too.
- V (2026-12-26): when the byte 0x1407B0792 is a unit's number and either the word 0x1407B076A is not 0 or the byte 0x1407B0790 has bit 7, every tile mark is cleared and only that unit's tile is marked, so the action has that one unit.
- V (2026-12-26): a result is worked out for every unit of the list; the cut to the first 16 comes after that (0x140281EEA).
- V (2026-12-26): the result block (+0x1BE) of a unit that falls to that cut stays filled (Battle_ResolveAction fills it).
- V: a push is a pass of its own: with bit 7 of the byte 0x1407B0790 set at its end it asks for another pass (summary +24 = 1) and does not count the strike (0x1407B0763); that pass has the one unit named at 0x1407B0792 as its target, and ends with the word 512 at summary +20.

## State touched

- Calls: [BattleAction_GetRangeInfo](BattleAction_GetRangeInfo.md), [Battle_BuildTargetList](Battle_BuildTargetList.md), [Battle_ResolveAction](Battle_ResolveAction.md), [Action_SetWeaponItem](Action_SetWeaponItem.md), [sub_140281A64](sub_140281A64.md)
- Writes: [ActionResultSummary.targets](../structs/ActionResultSummary.md#targets), [ActionResultSummary.target_count](../structs/ActionResultSummary.md#target_count)

## Referenced by

- Appears in flows: [AbilityLifecycle](../flows/AbilityLifecycle.md)
- Called by: [Ai_SimulateActionOnTargets](Ai_SimulateActionOnTargets.md), [BattleAct_Step](BattleAct_Step.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md), [AnActionAppliesToAtMostSixteenTargets](../behaviors/AnActionAppliesToAtMostSixteenTargets.md), [AnActionsStrikes](../behaviors/AnActionsStrikes.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md), [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [WeaponAttackStrikes](../behaviors/WeaponAttackStrikes.md)

## Notes

In game 2026-10-30 an ability of id 512 reached this record as 512: the stock sentinel value. sub_140282754 is the distance sort: it reads the actor's tile (record +0x4F / +0x50) and each candidate's, in ascending Manhattan distance. Earlier sheet name: Battle_ResolveTargets.

## Open questions

What sets xmmword_1407B0790's low byte (the sentinel case): I, a reflected or bounced effect. The difference between the dword_14186AF9C path and the normal path (charged or immediate action).
