# g_MoveStepTarget

- **Kind:** global
- **Address:** `0x1418827C8`
- **Type:** `int16[3]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tile being tested: x, y and layer as three words. Battle_MoveRange_CheckStep sets the layer from its variant and reads x and y (the spread sets them for each neighbour); Battle_MovePath_StepBack and Battle_MovePath_JumpBack set x and y for each tile the unit may have come from, which Battle_MovePath_TestStep then tests.

## Open questions

None recorded.
