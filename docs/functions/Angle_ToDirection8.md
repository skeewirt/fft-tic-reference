# Angle_ToDirection8

- **Address:** `0x1400FD150`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int Angle_ToDirection8(int degrees)`
- **Callers:** ContinuousConfirm_SetMarkerTexture, MarkerSprite_Animate
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns an angle in degrees into one of eight directions, 0 to 7, in 45-degree sectors.

## Behavior

- V: 45-degree sectors, result 0..7.

## Referenced by

- Called by: [ContinuousConfirm_SetMarkerTexture](ContinuousConfirm_SetMarkerTexture.md), [MarkerSprite_Animate](MarkerSprite_Animate.md)

## Open questions

None recorded.
