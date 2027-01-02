# BattleMsg_Dispatch

- **Address:** `0x1402387C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMsg_Dispatch(int kind, int arg, int unit, int a4, int enable, BattleActionCopy *action)`
- **Callers:** 43 direct call sites; first read: sub_1402025E0, BattleTurn_EventCheck, sub_140202E0C, sub_140203AB4, sub_140203CC8, sub_140203ED4, sub_14020435C, BattleTurn_EndEventCheck, sub_1402059AC, sub_14020A7F0, sub_140210AF0, BattleMsg_AnnounceAction
- **Callees:** BattleMsg_SetKind6, BattleMsg_SetKind1, BattleMsg_SetKind3, BattleMsg_SetKind9, SceneTask_Start, Item_CountOwnedAndEquipped, Item_GetRecord, sub_140233588, sub_140238360, Battle_CheckOutcome, Unit_FindByCharacter, SceneVar_Read, SceneVar_Write, BattleAction_StartScript, SceneTransition_CheckTables, sub_140236378

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the battle message record from an event: switches on the message kind and writes the kind and id of up to three record entries, starts the message scene tasks and resets the action-list widget states. Case 7 is the message that names the action a unit takes.

## Behavior

- V: a1 selects the message kind; a3 is a unit index (above 0x14 the unit pointer is null, otherwise g_BattleUnitTable + 512 * a3); a6 points at an action copy read at byte +1, word +2 (the ability word) and word +8.
- V: case 7 (an action message): the word at a6+2 is masked to 9 bits; a value in 60..85 writes entry 0 kind 7 with id + 0xB7C4, any other value writes entry 0 kind 6 with id = masked word + 0x7000 through BattleMsg_SetKind6.
- V: case 6 and 9 store the masked ability word in dword_142FD3590, start scene task 4 (sub_140233588) and pass the unit index and that id to it in the task slot.
- V: case 11 writes entry 0 kind 6 with id = a2 + 0x7000.
- V: case 10 writes entry 0 kind 3 with the low byte of a4.
- V: case 15 is the item message: entry 0 kind 9 with the item id, entry 1 kind 9 with the same id, and entry 2 kind 1 with the row's count field when the owned count has reached 99; g_InventoryCounts is incremented.
- V: case 17 covers the numbered battle messages (a2 in 39..45, 28..29, 46, 47, 50..52) through kind 1 / kind 3 / kind 4 entries and word_140809FA2 codes.
- V: a1 == 8 is the battle's end check, run after a unit's action (a3 = the acting unit, stored in dword_1407DC494); it does nothing while scene variable 39 is 410..425 or word_140D408E8 is set, and with the caller's mode 1 (rdi) it skips to the end.
- V: kind 8, first test: Battle_CheckOutcome() < 0, or any of the characters 1, 2, 3 for which Unit_FindByCharacter returns -3 (present but Crystal / Chest, or gone with +437 == 0x80), with scene variable 509 at 0: scene variable 39 = 400 and BattleAction_StartScript(0, 255, 255) (mode 2 instead returns 2 with 400 parked in dword_142FF8274).
- V: kind 8, then: in a battle with trigger rows (g_BattleTriggerChainCount set) SceneTransition_CheckTables runs them and starts the event one of them fired (mode 2: parks it in g_BattleParkedEvent and puts scene variable 39 back); when none fires the call returns 1 with no other test. In a battle with no rows: with scene variable 509 set, event 401 (403 when scene variable 510 is set: a test battle) is started, otherwise Battle_CheckOutcome() == 0 starts event 402 (mode 2 parks 401 / 402 instead). An event started or parked returns 2; nothing started returns 1.
- V: kind 8 also does nothing (returns 1) while the qword at +0x890 of the object at off_140783088 is set; its unit (a3) is stored in g_BattleCheckUnit once these guards pass.
- V (seen live 2026-12-07, random battles at the Siedge Weald): event 400 is the defeat: Ramza fell and kind 8 set scene variable 39 to 400, then the Game Over screen; event 402 is the victory: the last enemy down, kind 8 set 402 and the victory page task (EventMode_Dispatch mode 2) ran.
- V (seen live 2026-12-07, a random battle at the Siedge Weald): kind 8 set scene variable 39 to 401 at the battle's opening, after the deployment: event 401 is the battle's start event (EventMode_Dispatch ran modes 8 and 0 for it), not an end.
- I: the function is the battle message dispatcher: it fills the record entries that sub_1401EC01C then renders.
- ?: the meaning of a2, a4 and a5 outside the cases named above; the remaining cases.
- V (2026-12-26): 0xFF for the unit means none: Battle_CheckEventsForNoUnit gives it with kind 8.

## State touched

- Calls: [BattleMsg_SetKind6](BattleMsg_SetKind6.md), [BattleMsg_SetKind1](BattleMsg_SetKind1.md), [SceneTask_Start](SceneTask_Start.md), [Item_GetRecord](Item_GetRecord.md), [sub_140233588](sub_140233588.md), [Battle_CheckOutcome](Battle_CheckOutcome.md), [Unit_FindByCharacter](Unit_FindByCharacter.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md), [BattleAction_StartScript](BattleAction_StartScript.md), [SceneTransition_CheckTables](SceneTransition_CheckTables.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md), [g_InventoryCounts](../globals/g_InventoryCounts.md)
- Writes: [g_InventoryCounts](../globals/g_InventoryCounts.md), [g_MessageDescriptor](../globals/g_MessageDescriptor.md)

## Referenced by

- Appears in flows: [AbilityLifecycle](../flows/AbilityLifecycle.md), [BattleEventStartFlow](../flows/BattleEventStartFlow.md)
- Called by: [BattleAct_EndStep](BattleAct_EndStep.md), [BattleMsg_AnnounceAction](BattleMsg_AnnounceAction.md), [BattleMsg_PopQueue](BattleMsg_PopQueue.md), [BattleTarget_AskAnchor](BattleTarget_AskAnchor.md), [BattleTarget_Open](BattleTarget_Open.md), [BattleTurn_EndEventCheck](BattleTurn_EndEventCheck.md), [BattleTurn_EnterNextStep](BattleTurn_EnterNextStep.md), [BattleTurn_EventCheck](BattleTurn_EventCheck.md), [Battle_CheckEventsForNoUnit](Battle_CheckEventsForNoUnit.md), [Battle_ShowJobLevelUp](Battle_ShowJobLevelUp.md), [Battle_ShowUnitLevelUp](Battle_ShowUnitLevelUp.md), [sub_14020435C](sub_14020435C.md)
- Observed behaviours: [BattleEventChecksPerTurn](../behaviors/BattleEventChecksPerTurn.md), [ItemStackOfNinetyNineIsCheckedByEachCaller](../behaviors/ItemStackOfNinetyNineIsCheckedByEachCaller.md), [TestBattleModeVariable510](../behaviors/TestBattleModeVariable510.md), [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)
- Reads tables: [BattleMenuSteps](../tables/BattleMenuSteps.md)

## Notes

The name is ours (IDB: sub_1402387C4). The function is 0x97D bytes. Entries are 0x20C bytes from the object's +8: kind at entry+0, the id or actor dword at entry+4, the 512-byte text at entry+0xC; the kind-6 resolver stores id + 10000 at entry+8.

## Open questions

What a2, a4 and a5 are for the cases not read; which code calls case 7 for a player action; what the pointer tables around 0x140801500 hold.
