# ContinuousConfirm_IsMoving

- **Address:** `0x14014FDD4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int ContinuousConfirm_IsMoving(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousConfirm_OnMoveWait
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

True while any state of the continuous_battle_timelines_4 list (+0x20) is still playing.

## Behavior

- V: returns 1 while any +0x20 state is still playing (its state byte +105).

## Referenced by

- Called by: [ContinuousConfirm_OnMoveWait](ContinuousConfirm_OnMoveWait.md)

## Open questions

None recorded.
