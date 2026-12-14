# AfterBattle_ShowLeavingUnits

- **Address:** `0x1402C72B8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void AfterBattle_ShowLeavingUnits(void)`
- **Callers:** EventMode_Dispatch (mode 6, as a task entry)
- **Callees:** Resource_GetSlotObject, AfterBattle_ListLeavingUnits, SceneTask_Terminate, SceneTask_WaitFrame, sub_1401DB4E4, SceneTask_FindFree, SceneTask_Start, sub_1402C52F0, sub_1401D1F28, UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey, sub_1400F71E8, sub_1402B20C0, sub_1400F4BCC, sub_140103C50, sub_1402CBCA0, sub_140291490, PreviewUnit_BuildSpriteRecord, CharaRender_RegisterSlot, sub_1400EB228, sub_1400EB2F8, sub_140142EDC, sub_1402C7244, sub_1401FA5F0, sub_140214134, memcpy, sub_1401EDD50, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401EC278, sub_1403D4534, Str_Format, sub_1402C3570, sub_1401E8B7C, sub_14021E7FC, GUIWidget_FindFirstKind1Component2, GUINode_FindState, GUINode_PlayState, sub_1400EB5F4, sub_1402F7F4C, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The after-battle scene task (event opcode 0x78, mode 6) that shows each unit AfterBattle_ListLeavingUnits lists (the Desertion page, the unit's line) and then empties its save record.

## Behavior

- V: the event opcode 0x78 dispatcher starts this body for mode 6, in the same way it starts the other mode bodies.
- V: it shares the scene setup with the mode 5 body: resource slot, scene variables, preview sprite records and CharaRender slots.
- V: the node states it drives include Show, Hide, ShowBalloon, ShowUnit, HideUnit and ShowDesertion.
- V: the extra desertion state is the only node name that does not appear in the mode 5 body.
- V: it waits with SceneTask_WaitFrame and ends with SceneTask_Terminate, like the other mode bodies.
- V: it has no direct caller; the mode dispatcher reaches it as a task entry.
- I: the desertion marker makes this the scene body used when a unit leaves the party or the battle, which is why the skeleton is shared with the balloon task.
- V (2026-12-13): sub_1402C5D68 is AfterBattle_ListLeavingUnits, the list it shows; the task ends at once when it lists nothing. ?: what sub_1402C7244 prepares.
- V: the line it speaks comes from the UnitPartMessage (table 191): the unit's voice pattern (job byte +0x03 and CharaName id +0x1FC through Unit_GetVoicePatternId) selects the row, and a 0 / 1 selector picks the label at +0x4 or +0x8.
- V: the label is opened as a Panzer text (sub_1401EC278), formatted with Str_Format and shown through sub_14021E7FC and the event message task.
- I: the table is the one the voice-pattern columns feed: UnitPartMessage and UnitWarnMessage are keyed by voice pattern like SpellMessage.
- V (2026-12-13): the selector is the entry's kind (dword_14376CE10: 0 low Brave, 1 high Faith); after each unit's pages its save record's +1 is set to 0xFF: the unit is gone.
- V (seen live 2026-12-13, a party unit with Brave 3 at the end of a won battle): a 'Desertion' page ('This unit left the party due to having faith of 95 or higher or bravery of 5 or lower.') with the unit's panel, then its line in a balloon ('I fear my courage has deserted me. I can no longer fight for you.' for a woman's generic voice), then 'This unit left your party.' (footer Next); each page waits for confirm, and the unit was gone from the party after.

## State touched

- Calls: [Resource_GetSlotObject](Resource_GetSlotObject.md), [AfterBattle_ListLeavingUnits](AfterBattle_ListLeavingUnits.md), [SceneTask_Terminate](SceneTask_Terminate.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [SceneTask_FindFree](SceneTask_FindFree.md), [SceneTask_Start](SceneTask_Start.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1400F4BCC](sub_1400F4BCC.md), [PreviewUnit_BuildSpriteRecord](PreviewUnit_BuildSpriteRecord.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md), [sub_140214134](sub_140214134.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [Str_Format](Str_Format.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md)

## Notes

Was sub_1402C72B8 (renamed 2026-12-13 when its list and line were read). 
Whole function read (2802 bytes). The ShowDesertion state name is the distinguishing string.

## Open questions

None recorded.
