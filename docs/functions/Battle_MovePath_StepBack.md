# Battle_MovePath_StepBack

- **Address:** `0x14027D794`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Battle_MovePath_StepBack(void)`
- **Callers:** Battle_MovePath_Build, sub_14027DDB8, sub_14027E5D4
- **Callees:** Battle_MoveRange_OutOfBounds, Battle_MovePath_LeaveTarget, Battle_MovePath_CheckFrom, Battle_MovePath_TestStep, Battle_MovePath_KeepBest, sub_14027D8EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of the way back: of the tiles next to the current one, the best the unit can have come from.

## Behavior

- V: for each direction (4, for a mount more): Battle_MovePath_LeaveTarget prepares the current tile, then for each variant of the neighbour (layer 0 or 1, 2 and 3 a unit to cross) Battle_MovePath_CheckFrom and Battle_MovePath_TestStep(0); one that passes goes to Battle_MovePath_KeepBest.
- V: with one found, sub_14027D8EC makes it the current tile.

## State touched

- Calls: [Battle_MoveRange_OutOfBounds](Battle_MoveRange_OutOfBounds.md), [Battle_MovePath_LeaveTarget](Battle_MovePath_LeaveTarget.md), [Battle_MovePath_CheckFrom](Battle_MovePath_CheckFrom.md), [Battle_MovePath_TestStep](Battle_MovePath_TestStep.md), [Battle_MovePath_KeepBest](Battle_MovePath_KeepBest.md)

## Referenced by

- Called by: [Battle_MovePath_Build](Battle_MovePath_Build.md)

## Open questions

None recorded.
