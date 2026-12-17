# Battle_MovePath_KeepBest

- **Address:** `0x14027DBF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Battle_MovePath_KeepBest(int direction, int variant, int tilesBetween)`
- **Callers:** Battle_MovePath_StepBack, Battle_MovePath_JumpBack
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Keeps the best of the tiles the unit can have come from.

## Behavior

- V: with scratch byte +14 set: fewer tiles between first, then the smaller climb, then no turn. Else: no turn first, then the smaller climb.
- V: the tile, its layer, its unit and the mount's heights go to byte_141882800 to byte_141882808, where sub_14027D8EC reads them.

## Referenced by

- Called by: [Battle_MovePath_JumpBack](Battle_MovePath_JumpBack.md), [Battle_MovePath_StepBack](Battle_MovePath_StepBack.md)

## Open questions

None recorded.
