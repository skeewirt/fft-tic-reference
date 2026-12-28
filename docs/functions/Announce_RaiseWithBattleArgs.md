# Announce_RaiseWithBattleArgs

- **Address:** `0x140152494`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Announce_RaiseWithBattleArgs(int64_t a1, uint32_t row)`
- **Callers:** the deployment screen, the status screens and many other screens
- **Callees:** BattleMsg_FillArgs, Announce_Raise

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Raises a UIAnnounce row with its format arguments filled from the battle message object.

## Behavior

- V: it fills the arguments (BattleMsg_FillArgs, when the message object exists) and calls Announce_Raise.

## State touched

- Calls: [BattleMsg_FillArgs](BattleMsg_FillArgs.md), [Announce_Raise](Announce_Raise.md)

## Referenced by

- Called by: [BattleTarget_PickTileStep](BattleTarget_PickTileStep.md), [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md), [Deployment_HandleInput](Deployment_HandleInput.md), [Deployment_StepState](Deployment_StepState.md), [ErrandPicker_OnConfirm](ErrandPicker_OnConfirm.md), [ErrandPicker_TogglePick](ErrandPicker_TogglePick.md), [JobPage_ListInput](JobPage_ListInput.md), [PoachersDen_RouteInput](PoachersDen_RouteInput.md)

## Open questions

None recorded.
