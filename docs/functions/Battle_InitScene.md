# Battle_InitScene

- **Address:** `0x1402C8818`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Battle_InitScene(void)`
- **Callers:** sub_1402CB9E8
- **Callees:** AfterBattle_StoreUnits, SceneTask_Terminate, sub_1402F7E90, Resource_GetSlotObject, sub_1402C4D1C, sub_1401DB4E4, sub_1401442FC, sub_1402B20C0, sub_140103C50, sub_1402CBCA0, sub_1400EB3AC, sub_1400EB408, BattleJoinAddon_Show, UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey, GUINode_StopState, GUINode_PlayStateAtFrame, sub_1400F4BCC, SceneTask_WaitFrame, GUINode_FindState, GUINode_PlayState, sub_1401FA5F0, sub_140226208, sub_140220E5C, sub_1402C83C0, sub_1402C7E2C, GUINode_FindPartByName, sub_1401440FC, sub_140144974, sub_1400FC6D8, Input_TestAction, sub_1400F5B0C, UIAgentCursor_Show, sub_14013F634, sub_1402C8440

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The after-battle 'New Party Member' screen, started by event opcode 0x78 mode 7 in battle-end events: when units ask to join the party (AfterBattle_StoreUnits lists them) it shows each one with Recruit / Refuse and waits for the choice. (Its name is older than this reading; the screen is not a battle start.)

## Behavior

- V: the event opcode 0x78 dispatcher starts this body for mode 7, the battle-start mode.
- V: it copies the battle message/left-panel state and initialises the battle scene objects through AfterBattle_StoreUnits and sub_1402C4D1C.
- V: the UI nodes it drives are named Select, ShowSelectButton, HideSelectButton, ShowUnitInfo, Collision00, ButtonSelect01 and ButtonSelect02.
- V: the unit markers and their sprites are created through the CharaRender helpers and the per-unit preview records.
- V: the cursor is shown with UIAgentCursor_Show and the scene waits with SceneTask_WaitFrame.
- V: it polls Input_TestAction for the battle buttons and reads the merged button mask.
- V: the function has one caller, the opcode 0x78 mode dispatcher, and ends with SceneTask_Terminate.
- V (seen live 2026-12-07): the screen it drives is ffto_battle_join.uib, 'New Party Member / A unit wishes to join your party.', with the joining unit's panel and the buttons Recruit and Refuse (an enemy put on the player's side in a random battle, then the battle won). An older line here called it the battle init: wrong.
- ?: what sub_1402C8440 and sub_1402C83C0 build after the units are placed; neither was decoded.
- V (2026-12-05): it is the mode-7 task of event opcode 0x78 (EventMode_Dispatch runs it unless the event is replayed from the event viewer); in the stock enhanced scripts mode 7 appears only in battle-end events, together with modes 2 to 6 (76 uses).
- V (seen live 2026-12-05, a won random battle at Siedge Weald): the battle-end event reached mode 7, but AfterBattle_StoreUnits returned 0 and the task ended at its first test, before it read tbl_BattleSceneWindowTemplatesLang0 / Default (no trace hit on either load).
- V: when it goes on, it points g_BattleMenuBlock (the legacy menu engine's window records) at one of the two template tables, by text language, and drives Enhanced GUI nodes (GUINode_FindState, GUINode_PlayState, UIAgentCursor_Show).
- V (seen live 2026-12-07, English text): it reached the template load at 0x1402C8905 and took tbl_BattleSceneWindowTemplatesDefault; while the screen waited and the glove moved between Recruit and Refuse, hardware watches on g_BattleMenuBlock and on template bytes +0..+0x0F, +0x20..+0x27 and +0x1B0 saw no access. The function only saves the pointer (0x1402C8936), sets it (0x1402C8945) and restores it (0x1402C9F24), and nothing it calls, two levels down, reads it: the templates are not used by the Enhanced screen.

## State touched

- Calls: [AfterBattle_StoreUnits](AfterBattle_StoreUnits.md), [SceneTask_Terminate](SceneTask_Terminate.md), [Resource_GetSlotObject](Resource_GetSlotObject.md), [sub_1402C4D1C](sub_1402C4D1C.md), [BattleJoinAddon_Show](BattleJoinAddon_Show.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [sub_1400F4BCC](sub_1400F4BCC.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [sub_140226208](sub_140226208.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [sub_1400FC6D8](sub_1400FC6D8.md), [Input_TestAction](Input_TestAction.md), [sub_1400F5B0C](sub_1400F5B0C.md), [UIAgentCursor_Show](UIAgentCursor_Show.md)

## Referenced by

- Called by: [EventMode_Dispatch](EventMode_Dispatch.md)
- Observed behaviours: [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md)

## Notes

Whole function read (5982 bytes). The node names are string operands; the battle-init role is also the one the battle UI notes give.

## Open questions

None recorded.
