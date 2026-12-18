# Battle_MovePath_CheckFrom

- **Address:** `0x14027D2F8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_MovePath_CheckFrom(int variant)`
- **Callers:** Battle_MovePath_StepBack, Battle_MovePath_JumpBack
- **Callees:** Battle_MoveRange_CeilingAbove

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Prepares a tile the unit may have come from: its edge, the underside over it and its budget record.

## Behavior

- V: variants 0 and 1 are the two layers, 2 and 3 a unit standing there (flag 0x08); for a mount the six heights at 0x1406732F4.
- V: copies the target's height (byte_1418827E0) to byte_14188280C, where Battle_MovePath_TestStep reads it.
- V: a water tile's height is raised by 2 x its depth for a unit with a water ability (word_14188261C, mask 0xC0), less 2 with bit 0x40, as Battle_MoveRange_CheckSource does.
- V: returns 4 for a tile nobody can stand on, 5 for a steep one, 1 to 3 for the other variants' refusals, 0 when it may be.

## State touched

- Calls: [Battle_MoveRange_CeilingAbove](Battle_MoveRange_CeilingAbove.md)

## Referenced by

- Called by: [Battle_MovePath_JumpBack](Battle_MovePath_JumpBack.md), [Battle_MovePath_StepBack](Battle_MovePath_StepBack.md)
- Observed behaviours: [MoveCodeKeepsTileNumbersInSixteenBits](../behaviors/MoveCodeKeepsTileNumbersInSixteenBits.md)

## Open questions

None recorded.
