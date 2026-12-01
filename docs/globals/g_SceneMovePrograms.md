# g_SceneMovePrograms

- **Kind:** global
- **Address:** `0x1407B2340`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

void *[18]: the movement programs a scene unit runs each frame, by its +0x93 (0 = none). Sequence command 0xFF 0xC1 k n starts program k + 2 with a count of n. Read: 4 / 8 MoveProgram_ToTarget (with / without height), 12 MoveProgram_Rise, 13 MoveProgram_Fall, 16 MoveProgram_HopHome, 17 MoveProgram_RiseWithSound; 1..3, 5..7, 9..11, 14, 15 not read

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Open questions

None recorded.
