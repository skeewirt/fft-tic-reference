# EffectCb_SweptSurfaceMeshHalf

- **Address:** `0x14035C330`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SweptSurfaceMeshHalf(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D2FA4, sub_14034FA60, sub_1400D42A8, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the same spinning curved surface as EffectCb_SweptSurfaceMesh but with 32 quads per buffer.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- I (state 1): not read; the allocation of 11808 bytes (2 x 32 sprite records of 184 bytes) was seen in the code and state 1 is assumed to initialise them as in the other mesh callbacks.
- V (state 2): blends position, size, spin and growth by the curve rows; builds 3 rings of 9 points (angle step 128 of 4096) in g_MoveRangeScratch; projects them with sub_14034FA60 and sub_1400D42A8, or with Math_RotateTranslateVector (12 calls) in the normal path; then mirrors the quarter turn by negating and swapping x and z for the other quarters; colours come from tbl_EaseCurvesSetG and dword_14071EFB4 rows; links the quads in the ordering table by depth. Effect 464 adds 3 to the UV size.
- V (state 3): two-call delayed free using the flag at buffer +11804.
- V: 32 quads per buffer through sub_1400D42A8 and EffectNxd_SpriteKindA.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14035C330). Callback ids: 119, 160, 195. Half-size relative of EffectCb_SweptSurfaceMesh (64 quads, 23584 bytes).

## Open questions

? State 1 was only summarised from the allocation size and the buffer layout. The geometry of the shape was not worked out.
