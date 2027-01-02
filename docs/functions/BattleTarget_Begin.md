# BattleTarget_Begin

- **Address:** `0x1402071F4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTarget_Begin(void)`
- **Callers:** Battle_StateConfirmAction, sub_14020A7F0, BattleTarget_AnswerStep, sub_140210AF0
- **Callees:** SceneObject_GetSelected, BattleAction_ConfirmCommand, sub_140206F90, TileOverlay_SetMarkBit, sub_1401EB530

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Begins the aim of the chosen ability by the kind of its range.

## Behavior

- V: scene unit +400 (BattleRange_MarkRing's answer): 0 and 1 set g_BattleState to 23 and mark the tiles in reach; 2 goes straight to sub_140206F90; 3 and -1 go back to the menu (BattleAction_ConfirmCommand(0)).

## State touched

- Calls: [SceneObject_GetSelected](SceneObject_GetSelected.md), [BattleAction_ConfirmCommand](BattleAction_ConfirmCommand.md), [sub_140206F90](sub_140206F90.md), [TileOverlay_SetMarkBit](TileOverlay_SetMarkBit.md)

## Referenced by

- Called by: [BattleTarget_AnswerStep](BattleTarget_AnswerStep.md), [sub_14020A7F0](sub_14020A7F0.md)

## Notes

Was sub_1402071F4.

## Open questions

None recorded.
