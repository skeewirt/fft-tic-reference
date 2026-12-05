# EffectCb_TubeMesh8x8

- **Address:** `0x14034B9F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_TubeMesh8x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** memset, EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D42A8, sub_1400D31CC, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a spinning tube-like 3D mesh of 8 rings by 8 quads whose radius, height and colour change over time, positioned at a tile or an anchor point.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees any old buffer, allocates 23584 bytes and initialises 2 x 64 sprite records of 184 bytes (type 42, flag 31488, colour words -1, blend byte and flag word from emitter word +56 bits). Buffer +23560 is cleared, +23568 and +23580 zeroed; state becomes 2.
- I (state 2): blends emitter start/end values through the curve rows (position +40..+50, pivot +52/+54, rotation speed +112..+116, radius profile +120..+164, texture scroll +64..+72, size +188/+192, ease index +80), builds an array of 9 rings by 8 vertices (cosine/sine of an angle that advances by emitter +112..+116 per frame, radius growing along the rings by +120/+124 steps, vertex y accumulating +124..+136) in a local 1152-byte array, projects the vertices (Math functions sub_1400D31CC for the normal mode, or sub_1400D42A8 quad building when the special mode at dword_142E7FC98/unk_142E7FAFC is 1), writes UV coordinates by a scrolling offset (buffer +23562 wraps by emitter +52/+54 << 8), fills vertex colours with tbl_EaseCurvesSetA (+ unk_14071EA44 and dword_14071EA60 rows) scaled by the 3 colour curve values at emitter +36 and 128 when the flag 0x40 of +26 is clear, sorts each quad by the summed depth / 16 (limit 0x17F) and links it in the ordering table.
- V (state 3): two-call delayed free using the flag at buffer +23580.
- V: sprite quads (EffectNxd_SpriteKindA records of 184 bytes) with transformed vertices from sub_1400D31CC / sub_1400D42A8, 64 quads per buffer, two buffers alternated; linked into the ordering table at qword_140DE2BC8+1769640 by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_14034B9F0). Callback ids: 2, 4, 5, 6, 7, 14, 18, 19, 22, 29, 32, 34, 36, 38, 51, 52, 54, 55, 61, 74, 76, 80, 81, 82, 83, 84, 86, 87, 89, 105, 111. Same family as EffectCb_ProfiledTubeMesh (same buffer size 23584, same helpers and ease table): EffectCb_ProfiledTubeMesh uses a per-ring profile table unk_14071EDB0 and Math_RotateTranslateVector to place vertices; EffectCb_SweptSurfaceMesh is also 23584 bytes but builds a swept surface from only a quarter turn and mirrors it.

## Open questions

? Why this has both a 3D vertex path and a pre-projected path (selected by dword_142E7FC98/unk_142E7FAFC = 1) was not determined. The exact shape produced by the ring radius sequence (cylinder, cone or bowl) depends on emitter data.
