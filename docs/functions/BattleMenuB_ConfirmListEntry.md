# BattleMenuB_ConfirmListEntry

- **Address:** `0x1402EBA70`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMenuB_ConfirmListEntry(void)`
- **Callers:** none found (started as a task)
- **Callees:** sub_1402EB96C, EventTask_WaitFrame, EventTask_Start, sub_1402BA718, EventTask_Terminate (tail jump), sub_1402E8E54 (started as a task)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The twin of BattleMenu_ConfirmListEntry over the second menu family's globals: decides whether a confirmed list entry may be used now and, if not, which refusal to show.

## Behavior

- V: the cursor row is the word at +0x158 of the object at 0x14184B230; the acting unit is the slot in the high word of dword_140815200; the list kind is dword_143791D20; the list flag word is reached through the pointer at 0x14078DD68.
- V: it reads the entry's cost (+492), flag (+656) and copied charge-time (+820) bytes through the published list pointer at 0x14184A9B0, as the twin does, and chooses the same codes (insufficient MP, Silence, the item-list refusals; prompt codes for a charged entry).
- V: all paths meet at 0x1402EBBAF; a non-zero code is shown by starting sub_1402E8E54 with EventTask_Start, then it waits with EventTask_WaitFrame and ends by tail-jumping to EventTask_Terminate.
- V: the task has no direct caller; the battle HUD starts it as a task entry.

## State touched

- Calls: [EventTask_WaitFrame](EventTask_WaitFrame.md), [EventTask_Start](EventTask_Start.md), [EventTask_Terminate](EventTask_Terminate.md)

## Notes

sub_1402E8E54 is started as a task (its address is passed to EventTask_Start), not called directly. Named 2026-12-11 (before: BattleMsg_SetCellText, a wrong reading: it chooses a refusal, it does not set cell text). Whole function read (754 bytes). In an Enhanced battle only the first family's task was traced (see BattleMenu_ConfirmListEntry).

## Open questions

None recorded.
