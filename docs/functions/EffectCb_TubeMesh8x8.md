# EffectCb_TubeMesh8x8

- **Address:** `0x14034B9F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_TubeMesh8x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** memset, EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D42A8, sub_1400D31CC, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a tube of 9 rings of 8 points (8 rows of 8 quads) around an upright axis; every ring's radius and height, the turn, the texture scroll and the growth over time come from the emitter record.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees any old buffer, allocates 23584 bytes and initialises 2 x 64 sprite records of 184 bytes (type 42, flag 31488, colour words -1, blend byte and flag word from emitter word +56 bits). Buffer +23560 is cleared, +23568 and +23580 zeroed; state becomes 2.
- V (state 2, read in full 2026-12-30): 9 rings of 8 points an eighth of a turn apart; from ring to ring a step is added to the height and to the radius, and a second value to each step, so the outline is a straight or a curved wall. Quad i of row k spans rings k and k + 1 and points i and i + 1; each shows the whole picture rectangle, its lower edge on ring k. Colour per ring from tbl_EaseCurvesSetA (row = record +60, 9 values). The growth over time adds to every ring's radius. When dword_142E7FC98 is set and unk_142E7FAFC is 1 the corners go into the sprite record as scene coordinates (sub_1400D42A8), else as screen points (Scene_ProjectPoint), and quads are sorted by their summed depth / 16 (limit 0x17F). Every place it reads and the arithmetic: behavior EffectShapesDrawnInCode.
- V (state 3): two-call delayed free using the flag at buffer +23580.
- V: sprite quads (EffectNxd_SpriteKindA records of 184 bytes) with transformed vertices from sub_1400D31CC / sub_1400D42A8, 64 quads per buffer, two buffers alternated; linked into the ordering table at qword_140DE2BC8+1769640 by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)

## Notes

Buffer sizes and record counts checked against the code; state 2 read in full 2026-12-30. Name is ours (was sub_14034B9F0). Callback ids: 2, 4, 5, 6, 7, 14, 18, 19, 22, 29, 32, 34, 36, 38, 51, 52, 54, 55, 61, 74, 76, 80, 81, 82, 83, 84, 86, 87, 89, 105, 111. Same family as EffectCb_ProfiledTubeMesh (same buffer size 23584, same helpers and ease table): EffectCb_ProfiledTubeMesh takes each ring's radius from the table at 0x14071EDB0 and Math_RotateTranslateVector to place vertices; EffectCb_SweptSurfaceMesh is also 23584 bytes but has 3 rings of 32 columns: it works out a quarter turn and turns it three times.

## Open questions

? The tube's picture is moved by a texel or so for some effect numbers (5, 6, 7, 15, 65, 69, 73, 79, 174, 256), and effect 257's radius of 192 is read as 256: presumably fixes for the HD pictures.
