# Battle_MovePath_Write

- **Address:** `0x14027CC58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_MovePath_Write(void)`
- **Callers:** Battle_MovePath_Build, sub_14027DDB8
- **Callees:** sub_140283AB8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the way found as one byte a step.

## Behavior

- V: follows the step numbers the way back left in the mark records (byte 1, for units byte 2), from the unit to the chosen tile.
- V: a step: bits 6 and 7 the direction (0 = +x, 0x40 = -x, 0x80 = -y, 0xC0 = +y), bit 5 the layer, bit 4 over a unit, bit 3 and bit 2 a slope too steep to walk at its end and at its start, bits 0 and 1 the number of tiles less 1.
- V: byte_1437414B0 = the number of steps; byte_14374152D = the answer of sub_140283AB8 for the unit.

## Referenced by

- Called by: [Battle_MovePath_Build](Battle_MovePath_Build.md)
- Observed behaviours: [MoveCodeKeepsTileNumbersInSixteenBits](../behaviors/MoveCodeKeepsTileNumbersInSixteenBits.md)

## Open questions

None recorded.
