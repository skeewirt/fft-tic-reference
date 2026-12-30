# MarkerSprite_Animate

- **Address:** `0x1400FD49C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MarkerSprite_Animate(MarkerAnim *state, UIPart *part, int angle, int atRest)`
- **Callers:** ContinuousConfirm_UpdateMarker
- **Callees:** Angle_ToDirection8, MarkerSprite_SetPart

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Animates the walking marker sprite on the continuous-battle map.

## Behavior

- V: steps the walk frame (0..4, ping-pong, every 0.1 s), sets the direction from the angle unless at rest, then MarkerSprite_SetPart draws the frame.

## State touched

- Calls: [Angle_ToDirection8](Angle_ToDirection8.md), [MarkerSprite_SetPart](MarkerSprite_SetPart.md)

## Referenced by

- Called by: [ContinuousConfirm_UpdateMarker](ContinuousConfirm_UpdateMarker.md)

## Open questions

None recorded.
