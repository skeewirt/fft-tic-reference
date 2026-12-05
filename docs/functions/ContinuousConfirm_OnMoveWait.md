# ContinuousConfirm_OnMoveWait

- **Address:** `0x14014EADC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnMoveWait(ContinuousScreen *screen)`
- **Callers:** not recorded
- **Callees:** ContinuousConfirm_IsMoving, ContinuousConfirm_UpdateMarker, ContinuousConfirm_PlacePosition, sub_1400F4C54

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step while the marker moves.

## Behavior

- V: ContinuousConfirm_IsMoving true -> ContinuousConfirm_UpdateMarker; else it stops the kept point states, stops UI cues 0xAC and 0xAA (sub_1400F4C54), calls ContinuousConfirm_PlacePosition(chosen) and sets state 8.

## State touched

- Calls: [ContinuousConfirm_IsMoving](ContinuousConfirm_IsMoving.md), [ContinuousConfirm_UpdateMarker](ContinuousConfirm_UpdateMarker.md), [ContinuousConfirm_PlacePosition](ContinuousConfirm_PlacePosition.md), [sub_1400F4C54](sub_1400F4C54.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)

## Open questions

None recorded.
