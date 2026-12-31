# EffectCb_ProfiledTubeMesh

- **Address:** `0x140350DE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ProfiledTubeMesh(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** memset, EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D42A8, sub_1400D2FA4, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a ball: 9 rings of 8 points, widest in the middle and closed at both ends, its height a share of its radius.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 23584 bytes and initialises 2 x 64 sprite records of 184 bytes (same layout as EffectCb_TubeMesh8x8).
- V (state 2, read in full 2026-12-30): the outline is the five values at 0x14071EDB0 (4096 = the full radius, falling to 0 at the ends), used upwards and downwards from the middle ring; ring n from the middle lies n x a quarter of the radius x (height value + n x its change) / 256 above and below. 8 points a ring, an eighth of a turn apart. Colour per ring from tbl_EaseCurvesSetA (row = record +60). Every place it reads and the arithmetic: behavior EffectShapesDrawnInCode.
- V (state 3): two-call delayed free.
- V: 64 quads per buffer, sprite records through EffectNxd_SpriteKindA and sub_1400D42A8 / Math_RotateTranslateVector, linked by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)

## Notes

Buffer sizes and record counts checked against the code; state 2 read in full 2026-12-30. Name is ours (was sub_140350DE4). Callback ids: 21, 92, 95, 106. Same buffer size and helpers as EffectCb_TubeMesh8x8; differs by the fixed 5-ring profile table and the mirrored vertices instead of 9 rings of 8.

## Open questions

? Why the outline table has five values that are close to, not exactly, a quarter circle.
