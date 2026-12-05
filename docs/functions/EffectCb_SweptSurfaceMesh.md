# EffectCb_SweptSurfaceMesh

- **Address:** `0x14034DE90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SweptSurfaceMesh(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D2FA4, sub_14034FA60, sub_1400D42A8, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a spinning, accelerating curved 3D surface (dome, funnel or bowl) built from a quarter turn of 9 points per ring that is repeated four times, with scrolling texture and eased colour.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 23584 bytes: 2 x 64 sprite records of 184 bytes initialised (type 42, flag 31488, colour words -1, blend value from emitter +56); header counters zeroed; state set to 2.
- I (state 2): blends emitter values by curve rows; builds a vertex table in g_MoveRangeScratch of 9 points per ring (angle step 128 of 4096, so a quarter turn), with radius = start radius plus an accumulating term (buffer +23564 is an accumulating radius, +23568 its speed; both integrate emitter +120/+144 acceleration terms on the 4-bit step), and height accumulating with +124..+164; four rings. It projects the points with sub_14034FA60 (an indexed vertex fetch with mirror axis 0, 1 or 2) and builds 32 + 32 quads with sub_1400D42A8 when dword_142E7FC98/unk_142E7FAFC = 1, otherwise with Math_RotateTranslateVector. UVs scroll by emitter +68. Colour from tbl_EaseCurvesSetC, dword_14071EBD4 and dword_14071EBD8 rows times the three colour curves. Quads are sorted by depth and linked into the ordering table.
- V (state 3): two-call delayed free (flag at buffer +23580).
- V: 64 quads per buffer through sub_1400D42A8 or EffectNxd_SpriteKindA, two buffers alternated, linked into the ordering table by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_14034DE90). Callback ids: 8, 41, 43, 44, 45, 46, 47, 48, 49, 50, 56, 67, 79, 85, 97, 99, 104, 124, 127, 128, 152, 155, 158, 164, 167, 175, 178, 181, 184, 187, 191, 197. EffectCb_SweptSurfaceMeshHalf is the same generator with half the quads (11808-byte buffer, 32 quads per buffer, ease table tbl_EaseCurvesSetG).

## Open questions

? Counts of rings and the exact mirror table (the three axis arguments of sub_14034FA60) were not decoded. Shape of the resulting surface per effect is data dependent.
