# BUi_CommandAddonSetListTitle

- **Address:** `0x140156B40`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BUi_CommandAddonSetListTitle(void *addon, int mode)`
- **Callers:** BattleCommand_BuildScreen, sub_14022F868
- **Callees:** UIName_Key, GUINode_FindDescendant, GUINode_FindPartByName, UIText_Get, sub_14002620C, FormatArgs_Push, TextSlot_Apply, GUINode_StopState, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Titles the open command's list (ActionList's TextTitleSub) with the name of the Abilities row the cursor is on, and plays its Show or Hide state.

## Behavior

- V: when ActionList (addon +72) exists, reads the cursor row at addon +5612; only for rows 0..3 it takes the string of that row's Title part (the std::string at +216, its capacity at +240), else UIText_Get(3802).
- V: clears the format arguments (addon +5584 = +5576), pushes the string (FormatArgs_Push at +5568) and applies the text slot at +5504; mode 0 sets text 2711 and plays Hide, 1 text 2711 and Show, 2 text 2720 and Show.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [UIText_Get](UIText_Get.md), [sub_14002620C](sub_14002620C.md), [FormatArgs_Push](FormatArgs_Push.md), [TextSlot_Apply](TextSlot_Apply.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Notes

Was sub_140156B40.

## Open questions

None recorded.
