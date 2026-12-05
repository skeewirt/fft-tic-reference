# ContinuousConfirm_FocusPoint

- **Address:** `0x140150218`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_FocusPoint(UIAddonFFTOBattleContinuous *addon, int button)`
- **Callers:** ContinuousConfirm_OnInput, ContinuousConfirm_OnUpdate
- **Callees:** ContinuousConfirm_SetPointLabel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A button gets the cursor: shows its point on the map.

## Behavior

- V: stops all +0x08 point states and the +0x44 state, plays the +0x08 entry of the button, UI sound cue 0xAA, then ContinuousConfirm_SetPointLabel(button).

## State touched

- Calls: [ContinuousConfirm_SetPointLabel](ContinuousConfirm_SetPointLabel.md)

## Referenced by

- Called by: [ContinuousConfirm_OnInput](ContinuousConfirm_OnInput.md), [ContinuousConfirm_OnUpdate](ContinuousConfirm_OnUpdate.md)

## Open questions

None recorded.
