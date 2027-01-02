# MenuWindow_TestConfirm

- **Address:** `0x14022BA70`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char MenuWindow_TestConfirm(__int64 window, int row)`
- **Callers:** sub_14022F868, sub_14022C5E0, sub_14022CBE4, SceneMsgTask_Run, sub_140232434, sub_14023286C, sub_14023325C, sub_140237A10, sub_140321DB8
- **Callees:** Input_TestAction, SceneVar_Read, SceneTask_Start, sub_14022B9F4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests the confirm button for a menu window of the battle and acts on its row.

## Behavior

- V: nothing unless Input_TestAction answers yes for the confirm button (bit 32, action 26) on the button word behind off_1407DCB48 and the window is fully open (sub_14022B9F4). The callers set that bit themselves for a click.
- V: what follows is the row's word in the list at window +40 (a small negative number there counts for every row). Bit 0x1000 is taken off; below 0x100 it is the window of g_BattleMenuBlock (88 bytes each) whose task is started; negative, that many windows close; 1234 makes the chosen row -1.
- V: then the button word is 0 and the chosen row is written through the pointer at window +72.
- V (read live 2027-01-01): the list of a command's abilities is the window at g_BattleMenuBlock +264.

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [SceneVar_Read](SceneVar_Read.md), [SceneTask_Start](SceneTask_Start.md)

## Notes

Was sub_14022BA70.

## Open questions

? the numbers of the windows but 36 (BattleMenu_ConfirmListEntry), which every row of a command's list has.
