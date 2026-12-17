# Battle_MovePath_JumpBack

- **Address:** `0x14027D97C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Battle_MovePath_JumpBack(void)`
- **Callers:** Battle_MovePath_Build, sub_14027DDB8, sub_14027E5D4
- **Callees:** Battle_MoveRange_OutOfBounds, Battle_MoveRange_GapBlocked, Battle_MovePath_LeaveTarget, Battle_MovePath_CheckFrom, Battle_MovePath_TestStep, Battle_MovePath_KeepBest, sub_14027D8EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The same for jumps across tiles: the best tile two or more away in a straight line the unit can have jumped from.

## Behavior

- V: for each direction and each distance from 2 up to 1 + the horizontal jump (scratch byte +5): the same tests as Battle_MovePath_StepBack, with Battle_MoveRange_GapBlocked on every tile between.

## State touched

- Calls: [Battle_MoveRange_OutOfBounds](Battle_MoveRange_OutOfBounds.md), [Battle_MoveRange_GapBlocked](Battle_MoveRange_GapBlocked.md), [Battle_MovePath_LeaveTarget](Battle_MovePath_LeaveTarget.md), [Battle_MovePath_CheckFrom](Battle_MovePath_CheckFrom.md), [Battle_MovePath_TestStep](Battle_MovePath_TestStep.md), [Battle_MovePath_KeepBest](Battle_MovePath_KeepBest.md)

## Referenced by

- Called by: [Battle_MovePath_Build](Battle_MovePath_Build.md)

## Open questions

None recorded.
