# ContinuousConfirm_SetPointLabel

- **Address:** `0x140151464`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_SetPointLabel(UIAddonFFTOBattleContinuous *addon, int choice)`
- **Callers:** ContinuousConfirm_Setup, ContinuousConfirm_FocusPoint
- **Callees:** PlaceName_GetText

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the point name shown on the map for a button.

## Behavior

- V: node of the continuous_battle_timelines_5 list (+0x48) entry -> 'TextPointName' / 'Title' = PlaceName of the place_names (+0x38) entry.

## State touched

- Calls: [PlaceName_GetText](PlaceName_GetText.md)

## Referenced by

- Called by: [ContinuousConfirm_FocusPoint](ContinuousConfirm_FocusPoint.md), [ContinuousConfirm_Setup](ContinuousConfirm_Setup.md)

## Open questions

None recorded.
