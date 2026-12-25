# ContinuousConfirm_OnUpdate

- **Address:** `0x14014DC80`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnUpdate(ContinuousScreen *screen)`
- **Callers:** not recorded
- **Callees:** ContinuousConfirm_FocusPoint, ContinuousConfirm_SetMarkerTexture, sub_14014ECBC, sub_14014EDB0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Screen update of the continuous-battle screen (states 0 to 18).

## Behavior

- V: calls ContinuousConfirm_FocusPoint and ContinuousConfirm_SetMarkerTexture; on leaving it calls sub_14014ECBC and sub_14014EDB0, which end the BGM transition (modes 2 and 1).
- ?: the state numbers' meanings.
- V: the Save Progress button runs the save screen (SaveLoad_RunUntilClosed) with situation 1; a row whose battle_number is 1 has no such button.

## State touched

- Calls: [ContinuousConfirm_FocusPoint](ContinuousConfirm_FocusPoint.md), [ContinuousConfirm_SetMarkerTexture](ContinuousConfirm_SetMarkerTexture.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)

## Open questions

None recorded.
