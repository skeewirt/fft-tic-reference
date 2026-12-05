# ContinuousConfirm_UpdateMarker

- **Address:** `0x14015095C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_UpdateMarker(UIAddonFFTOBattleContinuous *addon, int choice)`
- **Callers:** ContinuousConfirm_OnMoveWait
- **Callees:** MarkerSprite_Animate

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Keeps the party marker's walking sprite pointing the right way while it moves along the route.

## Behavior

- V: turn_with_motion (+0x69) non-zero: every 8 frames the angle is computed from the marker part's movement (atan2, in degrees).
- V: otherwise the angle is marker_angle (+0x54) and the distance to the part named by the +0x48 entry gives the at-rest flag.
- V: then MarkerSprite_Animate(addon +960, marker part, angle, at rest).

## State touched

- Calls: [MarkerSprite_Animate](MarkerSprite_Animate.md)

## Referenced by

- Called by: [ContinuousConfirm_OnMoveWait](ContinuousConfirm_OnMoveWait.md)

## Open questions

None recorded.
