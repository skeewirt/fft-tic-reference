# ContinuousConfirm_SetMarkerTexture

- **Address:** `0x140150C4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_SetMarkerTexture(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousConfirm_Setup, ContinuousConfirm_OnUpdate
- **Callees:** Angle_ToDirection8, sub_1400FD0E4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the party marker's texture and starting direction.

## Behavior

- V: the texture row comes from sub_1400FD0E4 (Ramza's look chosen by user situation 1010 / 1020 / 1030) and the direction from Angle_ToDirection8(marker_angle, +0x54).
- ?: what else sub_1400FD0E4 returns (not read).

## State touched

- Calls: [Angle_ToDirection8](Angle_ToDirection8.md)

## Referenced by

- Called by: [ContinuousConfirm_OnUpdate](ContinuousConfirm_OnUpdate.md), [ContinuousConfirm_Setup](ContinuousConfirm_Setup.md)

## Open questions

None recorded.
