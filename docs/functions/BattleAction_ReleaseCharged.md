# BattleAction_ReleaseCharged

- **Address:** `0x140282E38`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAction_ReleaseCharged(uint16_t *reactionOut)`
- **Callers:** sub_140206344, Ai_SimulateActionOnTargets
- **Callees:** Unit_GetActionGateState, Unit_HasStatusGroup, Mem_CopyChecked, BattleAction_BuildUnitRequest, BattleAct_CheckUseAndPayMp, BattlePreview_BuildAction, sub_1402831D8, BattleAction_ApplyRequest

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the next reaction a result left pending: finds a unit whose reaction word is set, builds that reaction as its action request and returns the unit.

## Behavior

- V: returns -1 at once when the attacker slot dword_14186AFF4 is -1.
- V: walks the 21 unit records in slot order, skipping the attacker, a record with +0x01 = 0xFF, a word +0x1CE of 0, and (unless the word is 440) a unit whose Unit_GetActionGateState is non-zero, that is in status group 4, or any unit while g_BattleSimulating is 1.
- V: the word +0x1CE (result block +0x10, reaction_id) is the reaction to run; it clears the word and copies the unit's 20-byte request to xmmword_14186AF88 (restored when building fails).
- V: 442 (Counter), 435, 436 and 437 build a request through BattleAction_BuildUnitRequest: 442 as command 1 with ability 0 (a plain attack), 435 command 11 with the unit's word +0x1E6, 436 command 11 ability 147, 437 command 17 with the ability of the terrain the unit stands on.
- V: Counter's attack is aimed at the unit in g_BattleActorSlot (the turn's acting unit) by BattleAction_BuildUnitRequest, which refuses it when that unit stands outside the reacting unit's reach (read 2026-12-21).
- V: g_BattleStateGate is cleared before each unit is tested and set to 1 for the unit whose reaction it releases; it is left at 1 on return, so the reaction resolves with it set (Formula_ReactionPrecheck then refuses every reaction pick: a reaction is never answered), until the next call; a call that finds no unit leaves it at 0 (read 2026-12-21).
- V: 434 builds command 1 and then sets request bytes +1 = 1 and +10 = 5; 440 goes through sub_1402831D8; 441 uses an item on the unit itself: the first of a fixed list of three the party holds, or item 240 for a unit whose side bits (+0x1EE & 0x30) are set.
- V: any other id runs the reaction ability itself (refused when byte_14067F58A[id] has 0x30) aimed at the reacting unit's own tile; 446 is aimed at the attacker instead.
- V: on success it writes the reaction id to *reactionOut and returns the reacting unit's slot; with no pending reaction it writes 0 and returns -1.
- V (seen live 2026-12-12): it can take a reaction out of the word (cleared at 0x140282F31) and still return -1 when building it fails: a Chemist's Counter Tackle (436) aimed at an adjacent ally attacker was cleared and refused every time. sub_140206344 then adds 1 to the action phase (dword_142FCE87C, 2 -> 3) and the reactions of that action end, for every unit, whatever other unit still holds a word.
- V: for the pending reaction word 437 it reads the unit's tile terrain ability (0x140283105), sets the command to 17 (0x14028310E) and calls BattleAction_BuildUnitRequest (0x140283014) with command 17 and that ability; word 435 uses the unit's word +486 and 436 uses ability 147 with a different command.
- V (2026-12-27): despite the name, what it carries out is a pending reaction (the word +0x1CE). A charge that is due goes through BattleAct_CheckUseAndPayMp.

## State touched

- Calls: [Unit_GetActionGateState](Unit_GetActionGateState.md), [Unit_HasStatusGroup](Unit_HasStatusGroup.md), [Mem_CopyChecked](Mem_CopyChecked.md), [BattleAction_BuildUnitRequest](BattleAction_BuildUnitRequest.md), [BattleAct_CheckUseAndPayMp](BattleAct_CheckUseAndPayMp.md), [BattlePreview_BuildAction](BattlePreview_BuildAction.md), [BattleAction_ApplyRequest](BattleAction_ApplyRequest.md)

## Referenced by

- Appears in flows: [GeomancyCommandFromMenuToResolution](../flows/GeomancyCommandFromMenuToResolution.md)
- Called by: [Ai_SimulateActionOnTargets](Ai_SimulateActionOnTargets.md)
- Observed behaviours: [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [OnHitReactionsAreChosenBeforeTheHitTest](../behaviors/OnHitReactionsAreChosenBeforeTheHitTest.md), [OneOnHitReactionIsPickedByBitOrder](../behaviors/OneOnHitReactionIsPickedByBitOrder.md), [TerrainTableOnlyTheHarmfulBitIsRead](../behaviors/TerrainTableOnlyTheHarmfulBitIsRead.md), [WeaponAttackStrikes](../behaviors/WeaponAttackStrikes.md)
- Reads tables: [SkillsetTableMonster](../tables/SkillsetTableMonster.md), [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Read whole in IDA (2026-11-30). The name is older than this reading: it starts pending reactions (Counter and the rest), not charged abilities. Its caller sub_140206344 is the battle task step that tries, in order, First Strike (BattleAction_BuildReaction), a check of the attacker, then this. The reacting unit needs no hit: nothing here tests the result's hit flag. The reaction id it stores in word_14186AFF0 is the one sub_1403095E4 later turns into the reaction's own result (through Battle_ResolveAction).

## Open questions

? why 440 is started even when the unit is otherwise held back. ? why building Counter Tackle (436) failed in the live case above (BattleAction_BuildUnitRequest with command 11, ability 147 was not followed).
