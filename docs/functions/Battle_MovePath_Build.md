# Battle_MovePath_Build

- **Address:** `0x14027C7B4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *Battle_MovePath_Build(int unitSlot, uint8 x, uint8 y, uint8 layer)`
- **Callers:** sub_14020B270
- **Callees:** Battle_MoveRangeSetup, Battle_MoveRange_InitTiles, Battle_MovePath_StepBack, Battle_MovePath_JumpBack, Battle_MovePath_Write, Rng_Percent, sub_1400DF354

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the way a unit takes to the tile the player chose, from that tile back to the unit, and returns the list of its steps; null when the tile is refused.

## Behavior

- V: puts the tile into the scratch (bytes +10, +11, +12), calls Battle_MoveRangeSetup, and returns null when the tile has no lit mark (tile byte +5 bit 0x20), when no range is built (dword_1437414A4) or it is another unit's (dword_140808DF4).
- V: InitTiles runs with mode 2, so the budgets of the last build stay. From the chosen tile it looks for the neighbour the unit came from (Battle_MovePath_StepBack, then Battle_MovePath_JumpBack), goes there and repeats until it stands on the unit's tile; then Battle_MovePath_Write makes the steps.
- V: returns null when neither finds a neighbour (for a rider after a second try with the mount's variants). The player then reads 'Select a tile within movement range.' although the tile is lit.
- V: an occupied tile is refused unless it is a mount the unit may take (flag 0x20).
- V: Teleport (movement mode 1) has no steps: the answer is 0xFE with the tile behind it when the teleport works, else 0xFF. It fails 10 times of 100 for each tile past Move; never with bit 0x04 of the flag byte 0x141882624. BattleActionTeleportNotification tells the achievements which it was.
- V (2026-12-26): a path that ends on a mount keeps 0x80 + the mount's number at +0x7F; the drawing object holds the path from +0xA8 on, and sub_1401FD2D0 and sub_1401FE304 take the number out with & 0x7F.

## State touched

- Calls: [Battle_MoveRangeSetup](Battle_MoveRangeSetup.md), [Battle_MoveRange_InitTiles](Battle_MoveRange_InitTiles.md), [Battle_MovePath_StepBack](Battle_MovePath_StepBack.md), [Battle_MovePath_JumpBack](Battle_MovePath_JumpBack.md), [Battle_MovePath_Write](Battle_MovePath_Write.md), [Rng_Percent](Rng_Percent.md)

## Referenced by

- Observed behaviours: [MoveCodeKeepsTileNumbersInSixteenBits](../behaviors/MoveCodeKeepsTileNumbersInSixteenBits.md), [SomeUnitNumbersShareTheirByteWithFlags](../behaviors/SomeUnitNumbersShareTheirByteWithFlags.md)

## Notes

The result stands at 0x1437414B0: the number of steps, then one byte a step.

## Open questions

? what sets bit 0x04 of 0x141882624.
