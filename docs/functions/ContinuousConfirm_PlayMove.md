# ContinuousConfirm_PlayMove

- **Address:** `0x14014FC84`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_PlayMove(UIAddonFFTOBattleContinuous *addon, int choice)`
- **Callers:** ContinuousConfirm_OnConfirm
- **Callees:** sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the map movement of the chosen battle button.

## Behavior

- V: plays the state continuous_battle_timelines_4 (+0x20) entry 'choice' on the map node, and the UI sound cue 0xAC (sub_1400F4BCC).

## State touched

- Calls: [sub_1400F4BCC](sub_1400F4BCC.md)

## Referenced by

- Called by: [ContinuousConfirm_OnConfirm](ContinuousConfirm_OnConfirm.md)

## Open questions

None recorded.
