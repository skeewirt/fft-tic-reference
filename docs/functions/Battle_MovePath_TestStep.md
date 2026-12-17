# Battle_MovePath_TestStep

- **Address:** `0x14027D5E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_MovePath_TestStep(int tilesBetween)`
- **Callers:** Battle_MovePath_StepBack, Battle_MovePath_JumpBack
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests the step between the two prepared tiles the way round it was taken: headroom on both, the climb, and whether the budgets fit.

## Behavior

- V: refuses with 1 when the underside over the target is lower than the height of the tile before + the body (scratch byte 0x14188261B), with 2 and 3 when the underside over the tile before or over the target is lower than the target's height + the body; with 4 when a jump across tiles goes up, with 7 when the climb is above Jump.
- V: the target's height is the water's surface here. Battle_MoveRange_CheckStep, which lights the tiles, tests the same headroom from the bottom (it adds the depth after the test). So a deep tile under a low deck is lit for a swimmer and refused when it is chosen.
- V (tested live 2026-12-17): water 3 deep under a deck with its underside 2 steps over the surface: lit for a unit with Swim and refused; with 3 steps the unit went in.
- V: with byte_141882623 clear it sets word_1418827F2 when the budget of the tile before, less the target's cost and the tiles between, is the target's budget; with it set it spreads budgets itself (sub_14027DDB8's use).

## Referenced by

- Called by: [Battle_MovePath_JumpBack](Battle_MovePath_JumpBack.md), [Battle_MovePath_StepBack](Battle_MovePath_StepBack.md)

## Notes

A body of 6 half steps is 3 steps.

## Open questions

None recorded.
