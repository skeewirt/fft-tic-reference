# BattleCommand_BuildMenu

- **Address:** `0x1402EAD14`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleCommand_BuildMenu(void)`
- **Callers:** none found
- **Callees:** Unit_GetActionGateState, EventTask_Start, sub_1402BA718, EventTask_Terminate, sub_1402EB96C, sub_1402E9B64, BattleMenuB_BuildCommandList, sub_1402030E0, BattleCommand_BuildScreen, sub_140101CC8, BattleMenuB_ClearCommandList

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The battle command task: it reads the cell text of the command menu, starts the list and screen tasks, and runs the menu until the unit action is chosen.

## Behavior

- V: the task reads the 2-byte cell word through the menu list and subtracts 0x7000 from it, so the menu entries are text ids in the 0x7000 space.
- V: the word is stored to 0x14377D460 and 0x14377D462, the two cells the command labels use.
- V: BattleMenuB_BuildCommandList builds the item and throw lists for the second menu, and BattleCommand_BuildScreen builds the screen.
- V: it starts the helper tasks with EventTask_Start and waits for them through sub_1402BA718 and sub_1402EB96C.
- V: the task ends with EventTask_Terminate after the action is committed.
- V: it has no direct caller; the battle command dispatcher starts it as a task entry.
- I: this is the outer command menu task, because it owns the label cells and starts the screen rather than drawing rows itself.
- ?: which branch handles the cancel/back button; the task does not name it.
- V (seen live 2026-12-05, Enhanced, a random battle): a trace on its entry stayed at 0 hits while the command menu, the Abilities list, a job command's list and the battle System Menu were opened and closed; BattleMenu_RunStep ran 11 times meanwhile. It is reached only through four screen-descriptor records in the data section and sub_1402EB408; so tbl_CommandKindParams, which only it reads, is not read in Enhanced play.

## State touched

- Calls: [Unit_GetActionGateState](Unit_GetActionGateState.md), [EventTask_Start](EventTask_Start.md), [EventTask_Terminate](EventTask_Terminate.md), [BattleMenuB_BuildCommandList](BattleMenuB_BuildCommandList.md), [BattleCommand_BuildScreen](BattleCommand_BuildScreen.md), [BattleMenuB_ClearCommandList](BattleMenuB_ClearCommandList.md)

## Referenced by

- Reads tables: [CommandKindMessageOffsets](../tables/CommandKindMessageOffsets.md), [CommandKindParams](../tables/CommandKindParams.md), [CommandMenuSteps](../tables/CommandMenuSteps.md)

## Notes

Whole function read (1117 bytes). The 0x7000 subtraction is a fact about the cell word.

## Open questions

None recorded.
