# BattleDialog_IsOpen

- **Address:** `0x140140160`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool BattleDialog_IsOpen(void *owner)`
- **Callers:** Deployment_StepState, EventPanel_ShowWaitTask, EventMenu_NodeListTask, TurnPanel_HandleChangeDisplay, Game_MainLoop code and others
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether the battle dialog is up.

## Behavior

- V: returns byte +416 of the node at add-on +944 (the add-on at owner +160); false without either.

## Referenced by

- Called by: [Battle_StateConfirmAction](Battle_StateConfirmAction.md)

## Notes

Was sub_140140160.

## Open questions

None recorded.
