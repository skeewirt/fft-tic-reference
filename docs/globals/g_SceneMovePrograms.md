# g_SceneMovePrograms

- **Kind:** global
- **Address:** `0x1407B2340`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

void *[18]: the movement programs a scene unit runs each frame, by its +0x93 (0 = none). Sequence command 0xFF 0xC1 k n starts program k + 2 with a count of n. 1 a squash and stretch of the sprite's scale from tbl_SineTable; 2 rise 36 units over n frames; 3 settle to the ground over n frames; 4 / 8 MoveProgram_ToTarget (with / without height); 5 / 9 a straight glide back to the centre of the unit's own tile over n frames (with / without height; sub_14031777C), snapped there at the end; 6 a ballistic hop to the target (MoveProgram_ArcVelocity, aimed half the target's height above it); 7 a ballistic hop home and a fall to the ground, without the darkening of 16; 10 / 11 end at once; 12 MoveProgram_Rise; 13 MoveProgram_Fall; 14 an effect step (not read in full); 15 a short move relative to the target (I: not settled); 16 MoveProgram_HopHome; 17 MoveProgram_RiseWithSound. Seen live 2026-11-30: a sequence written for a test (0xFF 0xBF, program 8 over 6 frames, the hit, program 16, 0xFF 0xBE) made a unit dash four tiles to its target in a straight line with its afterimage trail behind it and arc back home; to end on a lower target the sequence needs program 4 (with height) and then program 3, since SceneUnit_ClampToGround holds a sprite that is not flagged airborne above the ground under it

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Open questions

None recorded.
