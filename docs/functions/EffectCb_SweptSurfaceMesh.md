# EffectCb_SweptSurfaceMesh

- **Address:** `0x14034DE90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SweptSurfaceMesh(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D2FA4, sub_14034FA60, sub_1400D42A8, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a round surface of 3 rings of 32 columns (2 rows of 32 quads) around an upright axis, rounder than the tube and with fewer rings.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 23584 bytes: 2 x 64 sprite records of 184 bytes initialised (type 42, flag 31488, colour words -1, blend value from emitter +56); header counters zeroed; state set to 2.
- V (state 2, read in full 2026-12-30): the values are the tube's, at the same places, with 3 rings and the ring height counted four times. It works out 9 points a ring, 128 of 4096 apart (a quarter turn with both ends); sub_14034FA60 gives the other three quarters by turning them: (x, z), (-z, x), (-x, -z), (z, -x). They are turned, not mirrored, so the texture runs one way all round. Colour per ring from tbl_EaseCurvesSetC (row = record +60, 3 values). Every place it reads and the arithmetic: behavior EffectShapesDrawnInCode.
- V (state 3): two-call delayed free (flag at buffer +23580).
- V: 64 quads per buffer through sub_1400D42A8 or EffectNxd_SpriteKindA, two buffers alternated, linked into the ordering table by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)

## Notes

Buffer sizes and record counts checked against the code; state 2 read in full 2026-12-30. Name is ours (was sub_14034DE90). Callback ids: 8, 41, 43, 44, 45, 46, 47, 48, 49, 50, 56, 67, 79, 85, 97, 99, 104, 124, 127, 128, 152, 155, 158, 164, 167, 175, 178, 181, 184, 187, 191, 197. EffectCb_SweptSurfaceMeshHalf is the same generator with half the quads (11808-byte buffer, 32 quads per buffer, ease table tbl_EaseCurvesSetG).

## Open questions

? Which stock effects rely on the texture position changes it makes for some effect numbers (15, 80, 88..94, 134, 235, 246, 256, 450, 461..463, 465, 466, 480).
