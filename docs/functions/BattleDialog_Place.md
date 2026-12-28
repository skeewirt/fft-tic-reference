# BattleDialog_Place

- **Address:** `0x1401402BC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleDialog_Place(void *owner, int place)`
- **Callers:** Deployment_ConfirmPlacement, EventPanel_ShowWaitTask, sub_140206F90, sub_14020D29C, sub_1400EE640 and others
- **Callees:** UIName_Key, GUINode_FindState, GUINode_PlayState, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the battle dialog at the top, centre or bottom of the screen.

## Behavior

- V: place 0, 1, 2 plays the state Top, Center or Bottom on the node at add-on +944 (the add-on at owner +160); another value does nothing.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Referenced by

- Called by: [BattleMsg_AskYesNo](BattleMsg_AskYesNo.md)

## Notes

Was sub_1401402BC.

## Open questions

None recorded.
