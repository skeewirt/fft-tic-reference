# ContinuousConfirm_FocusStay

- **Address:** `0x140150544`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_FocusStay(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousConfirm_OnInput
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The 'Save Progress' button gets the cursor: shows the stay state (continuous_battle_timeline_2, +0x44) instead of a point.

## Behavior

- V: stops all +0x08 point states and plays the +0x44 state.

## Referenced by

- Called by: [ContinuousConfirm_OnInput](ContinuousConfirm_OnInput.md)

## Open questions

None recorded.
