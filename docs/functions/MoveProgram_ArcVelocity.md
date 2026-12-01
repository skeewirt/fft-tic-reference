# MoveProgram_ArcVelocity

- **Address:** `0x140317964`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_ArcVelocity(const int16_t *from, const int16_t *to, int velocityOut[3])`
- **Callers:** MoveProgram_HopHome
- **Callees:** Fixed_Sqrt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out a ballistic hop between two points: the upward speed, the frame count and the horizontal speed.

## Behavior

- V: upward speed = Fixed_Sqrt(2 x g_SceneGravity x (from height - to height + 24)), stored negative (up) in velocityOut[1].
- V: frames = upward speed / g_SceneGravity + Fixed_Sqrt(48 x g_SceneGravity) / g_SceneGravity.
- V: velocityOut[0] = (to x - from x) x 4096 / frames, velocityOut[2] = (to z - from z) x 4096 / frames; returns frames.

## State touched

- Calls: [Fixed_Sqrt](Fixed_Sqrt.md)

## Referenced by

- Called by: [MoveProgram_HopHome](MoveProgram_HopHome.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140317964. The points are the position words (x, height, z).

## Open questions

None recorded.
