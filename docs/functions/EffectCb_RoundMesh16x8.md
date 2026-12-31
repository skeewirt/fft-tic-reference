# EffectCb_RoundMesh16x8

- **Address:** `0x1403554C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RoundMesh16x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D2FA4, sub_1400D42A8, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a dome: 9 rings of 16 points from the rim up to a point, its height a share of its radius.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 47136 bytes (2 x 128 sprite records of 184 bytes) and initialises them like the others; counters zeroed; state 2.
- V (state 2, read in full 2026-12-30): ring k stands at the angle 128 k of 4096: its radius is the dome's x the cosine, its height the dome's radius x the sine x the height value / 256 (upwards), so ring 0 is the rim and ring 8 the top; the height value grows by a second one at every ring. 16 columns, 256 of 4096 apart. Colour per ring from tbl_EaseCurvesSetA (row = record +60). Effects 71, 74, 452 and 464 move the picture's corner by 1 or 3. Every place it reads and the arithmetic: behavior EffectShapesDrawnInCode.
- V (state 3): two-call delayed free (flag at buffer +47132).
- V: 128 quads per buffer through EffectNxd_SpriteKindA after sub_1400D42A8 / Math_RotateTranslateVector.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)

## Notes

Buffer sizes and record counts checked against the code; state 2 read in full 2026-12-30. Name is ours (was sub_1403554C4). Callback ids: 27, 33, 88, 94, 100, 129, 159, 176, 179, 182, 185, 188. Larger relative of EffectCb_TubeMesh8x8 (8 columns, 64 quads); this one has 16 columns and 128 quads per buffer.

## Open questions

? Which effects rely on the changed corner of the picture (by 1 or 3).
