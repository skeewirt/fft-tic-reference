# Deployment_ConfirmPlacement

- **Address:** `0x1401F5CEC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Deployment_ConfirmPlacement(void *state)`
- **Callers:** Deployment_StepState, Deployment_HandleInput
- **Callees:** Deployment_PlaceUnitAtCursor, Battle_FindRecordByPartyIndex, UnitVoice_PlayForUnit, Deployment_CountPlaced, UIGuide_Show, BattleDialog_SetDialog

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Places the selected unit and opens the Commence dialog when the placement is complete.

## Behavior

- V: when the placement answers -2 it opens dialog 105, whose Yes places the unit without the command check.
- V: when the placed count reaches the smaller of the capacity and the number of listed units, the Commence dialog opens.

## State touched

- Calls: [Deployment_PlaceUnitAtCursor](Deployment_PlaceUnitAtCursor.md), [Battle_FindRecordByPartyIndex](Battle_FindRecordByPartyIndex.md), [UnitVoice_PlayForUnit](UnitVoice_PlayForUnit.md), [Deployment_CountPlaced](Deployment_CountPlaced.md), [UIGuide_Show](UIGuide_Show.md), [BattleDialog_SetDialog](BattleDialog_SetDialog.md)

## Referenced by

- Called by: [Deployment_HandleInput](Deployment_HandleInput.md), [Deployment_StepState](Deployment_StepState.md)

## Open questions

None recorded.
