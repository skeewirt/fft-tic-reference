# BattleJoinAddon_Show

- **Address:** `0x140143EA8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleJoinAddon_Show(void *addon, uint32_t mode)`
- **Callers:** Battle_InitScene
- **Callees:** PreviewUnit_BuildRecord, CharaRender_RegisterSlot, GUINode_FindState, GUINode_PlayState, PauseManager_Push, PauseManager_Tick, SoundManager_StartOrCancelTransition, UIName_Key, UIName_ReleaseKey, sub_140144B44, sub_140143254, sub_1400FB3B0, sub_1401D9174, sub_140409164

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens (mode 0 or 1) or closes (2 and up) the screen with Recruit / Refuse after a battle (ffto_battle_join.uib).

## Behavior

- V: opening plays the state Show, clears the choice (+3832 = -1), and draws a unit's figure at the part Unit of the node Select: PreviewUnit_BuildRecord(addon + 4076, 181, 0, 1, ?, 4, 1), so always save record 0, whoever leads the party.
- V: closing plays Hide and gives the drawing slots back (sub_1400FB3B0).

## State touched

- Calls: [PreviewUnit_BuildRecord](PreviewUnit_BuildRecord.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [PauseManager_Push](PauseManager_Push.md), [PauseManager_Tick](PauseManager_Tick.md), [SoundManager_StartOrCancelTransition](SoundManager_StartOrCancelTransition.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1401D9174](sub_1401D9174.md)

## Referenced by

- Called by: [Battle_InitScene](Battle_InitScene.md)

## Notes

Name is ours. Drawing slot 181 is used here only.

## Open questions

None recorded.
