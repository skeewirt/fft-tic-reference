# Battle_MovePath_LeaveTarget

- **Address:** `0x14027D0FC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_MovePath_LeaveTarget(int direction)`
- **Callers:** Battle_MovePath_StepBack, Battle_MovePath_JumpBack
- **Callees:** Battle_MoveRange_CeilingAbove

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Prepares the tile the way back stands on: the height of its edge, the lowest underside over it, and the height the unit is at there.

## Behavior

- V: the underside (byte_1418827DE) is the lowest one above the tile's edge, so above the bottom of a water tile; the unit's height (byte_1418827E0) is the edge + 2 x the water's depth, the surface, whatever ability the unit has.
- V: returns 1 when a steep tile (flag 0x40) would be left over its raised side.

## State touched

- Calls: [Battle_MoveRange_CeilingAbove](Battle_MoveRange_CeilingAbove.md)

## Referenced by

- Called by: [Battle_MovePath_JumpBack](Battle_MovePath_JumpBack.md), [Battle_MovePath_StepBack](Battle_MovePath_StepBack.md)

## Open questions

None recorded.
