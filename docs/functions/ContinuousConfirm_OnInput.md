# ContinuousConfirm_OnInput

- **Address:** `0x14014E454`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnInput(ContinuousScreen *screen)`
- **Callers:** not recorded
- **Callees:** ContinuousConfirm_FocusPoint, ContinuousConfirm_FocusStay, ContinuousConfirm_OnConfirm

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Menu input step of the continuous-battle screen (the screen object keeps its state at +64, the focused button at +80, the chosen button at +92).

## Behavior

- V: cursor moved to button i -> ContinuousConfirm_FocusPoint(i); on the last button of a layout with more than one button (the 'Save Progress' button) -> ContinuousConfirm_FocusStay.
- V: confirm (action 0x1A, UI cue 0x65) on a battle button -> ContinuousConfirm_OnConfirm; on the save button -> state 14 and a fade.

## State touched

- Calls: [ContinuousConfirm_FocusPoint](ContinuousConfirm_FocusPoint.md), [ContinuousConfirm_FocusStay](ContinuousConfirm_FocusStay.md), [ContinuousConfirm_OnConfirm](ContinuousConfirm_OnConfirm.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)

## Open questions

None recorded.
