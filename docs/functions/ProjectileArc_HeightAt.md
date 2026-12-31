# ProjectileArc_HeightAt

- **Address:** `0x140312424`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int ProjectileArc_HeightAt(int tangent, int distance)`
- **Callers:** Ai_ArcPathClear, EffectSequence_ProjectileFlight
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The height of a shot's arc over its start at a flat distance.

## Behavior

- V: height = x t - x x (1 + t t) / 336, x the distance in scene units (28 a tile), t the tangent of the launch angle; both arguments and the answer are x 4096.
- V: four ways through the same sum: it shifts earlier when the tangent is 8 or more, or the distance 256 or more, so nothing overflows.
- I: 336 = 2 x 168: a launch speed of about 7.4 units a step and a fall of about 0.327 units a step each step, so 168 units (6 tiles) is the farthest a level shot flies.

## Referenced by

- Called by: [Ai_ArcPathClear](Ai_ArcPathClear.md), [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md)
- Observed behaviours: [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

Name is ours.

## Open questions

None recorded.
