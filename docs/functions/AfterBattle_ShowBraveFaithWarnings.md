# AfterBattle_ShowBraveFaithWarnings

- **Address:** `0x1402C6514`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void AfterBattle_ShowBraveFaithWarnings(void)`
- **Callers:** EventMode_Dispatch (mode 5, as a task entry)
- **Callees:** Resource_GetSlotObject, SceneVar_Read, SceneTask_Terminate, AfterBattle_ListBraveFaithWarnings, sub_1401DB4E4, SceneTask_FindFree, SceneTask_Start, sub_1402C52F0, sub_1401D1F28, UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey, sub_1400F71E8, sub_1402B20C0, sub_1400EB5F4, sub_1400F4BCC, sub_140103C50, sub_1402CBCA0, sub_140291490, PreviewUnit_BuildSpriteRecord, CharaRender_RegisterSlot, sub_1400EB0A4, sub_1400EB174, GUINode_FindState, SceneTask_WaitFrame, sub_1400D6DAC, Input_TestAction, sub_1401FA5F0, sub_140214134, memcpy, sub_1401EDD50, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401EC278, sub_1403D4534, Str_Format, sub_1402C3570, sub_1401E8B7C, sub_14021E7FC, GUIWidget_FindFirstKind1Component2, GUINode_PlayState, sub_1401DB508, sub_1402F7F4C, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The after-battle scene task (event opcode 0x78, mode 5) that shows each Brave / Faith warning AfterBattle_ListBraveFaithWarnings lists: the unit's panel and the line its voice says.

## Behavior

- V: the event opcode 0x78 dispatcher starts this body for mode 5, in the same way it starts the other mode bodies.
- V: it obtains the scene resource slot through Resource_GetSlotObject and reads the scene variables it needs with SceneVar_Read.
- V: unit preview sprites are built with PreviewUnit_BuildSpriteRecord and registered with CharaRender_RegisterSlot.
- V: the UI node states it drives are named Show, Hide, ShowBalloon, ShowUnit and HideUnit; the strings are the node state names the widget looks up.
- V: the message text id is written into the shared text slot and the balloon is played through the UI state machine.
- V: it creates the scene task with SceneTask_Start, waits each frame with SceneTask_WaitFrame and ends with SceneTask_Terminate.
- V: the function has no direct caller; the mode dispatcher reaches it as a task entry.
- I: the body is a dialogue/balloon scene task, because the nodes it drives are the balloon and unit markers and it copies the shared text slot.
- ?: which event opcode argument selects mode 5; the dispatcher owns that switch.
- V: the line it speaks comes from the UnitWarnMessage (table 190): the unit's voice pattern (job byte +0x03 and CharaName id +0x1FC through Unit_GetVoicePatternId) selects the row, and a 0 / 1 selector picks the label at +0x4 or +0x8.
- V: the label is opened as a Panzer text (sub_1401EC278), formatted with Str_Format and shown through sub_14021E7FC and the event message task.
- I: the table is the one the voice-pattern columns feed: UnitPartMessage and UnitWarnMessage are keyed by voice pattern like SpellMessage.
- V (2026-12-13): it ends at once when scene variable 510 is set or when AfterBattle_ListBraveFaithWarnings lists nothing; then, for each entry of the list (count dword_14376CC68), it shows the panel of the battle record the entry names and waits for confirm (action 26) or action 21 before the line.
- V (2026-12-13): the selector is the entry's kind (dword_14376CE10: 0 Brave, 1 Faith); the third argument of Unit_GetVoicePatternId is whether the record has a save record (+2 not 0xFF); a pattern of 0 or a pattern with no row shows no line. The classic message number the list keeps (dword_14376CC70) is not what this screen shows.

## State touched

- Calls: [Resource_GetSlotObject](Resource_GetSlotObject.md), [SceneVar_Read](SceneVar_Read.md), [SceneTask_Terminate](SceneTask_Terminate.md), [AfterBattle_ListBraveFaithWarnings](AfterBattle_ListBraveFaithWarnings.md), [SceneTask_FindFree](SceneTask_FindFree.md), [SceneTask_Start](SceneTask_Start.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1400F4BCC](sub_1400F4BCC.md), [PreviewUnit_BuildSpriteRecord](PreviewUnit_BuildSpriteRecord.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md), [GUINode_FindState](GUINode_FindState.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [Input_TestAction](Input_TestAction.md), [sub_140214134](sub_140214134.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [Str_Format](Str_Format.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md)

## Notes

Was sub_1402C6514 (renamed 2026-12-13 when its caller list and line were read). 
Whole function read (3376 bytes). The node-state names are string operands in the body; the mode number is the one the event dispatcher documents.

## Open questions

None recorded.
