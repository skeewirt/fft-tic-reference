# ScreenTaskSet_Start

- **Address:** `0x1402E9EA4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ScreenTaskSet_Start(int set, int actorSlot, int targetSlot)`
- **Callers:** BattleUnitEditor_EventTask, sub_1402E9B64 (2 sites)
- **Callees:** sub_1402EC31C, EventTask_Start

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts a set of screen tasks on the event task table: the twin of BattleAction_StartScript.

## Behavior

- V: does nothing while the word 0x14184B240 is 1.
- V: writes the names of the 21 battle units one behind the other from the pointer 0x14184A8E0 on, in the same form as BattleUnitNames_WriteList.
- V: an actor other than 0xFF goes into the words 0x140815202 and 0x14078DE1A, a target other than 0xFF into 0x140815962 and 0x14078DE7A; 0xFF leaves what was there.
- V: starts ScreenTaskSet_Run in event task slot 2 unless that slot is in use, then writes the set's number to the first field of task block 1 and clears the next two.

## State touched

- Calls: [EventTask_Start](EventTask_Start.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Referenced by

- Observed behaviours: [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md)

## Notes

Source: exe code read 2026-12-26. 279 bytes, read whole.

## Open questions

None recorded.
