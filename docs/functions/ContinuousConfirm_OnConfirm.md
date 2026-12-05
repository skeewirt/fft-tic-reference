# ContinuousConfirm_OnConfirm

- **Address:** `0x14014E898`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnConfirm(ContinuousScreen *screen)`
- **Callers:** ContinuousConfirm_OnInput
- **Callees:** ContinuousConfirm_PlayMove

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A battle button was confirmed: hides the buttons and starts the map movement.

## Behavior

- V: the buttons play 'Hide', then ContinuousConfirm_PlayMove(chosen) runs.

## State touched

- Calls: [ContinuousConfirm_PlayMove](ContinuousConfirm_PlayMove.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)
- Called by: [ContinuousConfirm_OnInput](ContinuousConfirm_OnInput.md)

## Open questions

None recorded.
