# EffectCb_RoundMesh16x8

- **Address:** `0x1403554C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RoundMesh16x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D2FA4, sub_1400D42A8, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a full-circle 3D mesh of 16 columns by 8 rows (a bowl, cone or dome shape) that spins, grows and scrolls its texture.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 47136 bytes (2 x 128 sprite records of 184 bytes) and initialises them like the others; counters zeroed; state 2.
- V (state 2): blends emitter values (position +40..+50, spin +112..+116, radius growth +120..+160, UV scroll +64..+72, +52/+54 UV size) via the curve rows; computes 9 rings with a 17-point circle (angle step 256 of 4096 up to 4352) into the scratch (unk_1418826C4, unk_1418826CE, dword_141882604..) and projects them (sub_1400D42A8 in the special mode, otherwise Math_RotateTranslateVector); then writes colours with tbl_EaseCurvesSetA times colour curves and links 128 sprite quads by depth with EffectNxd_SpriteKindA. g_CurrentEffectNumber 71, 74, 452 and 464 adjust UV size by 1 or 3.
- V (state 3): two-call delayed free (flag at buffer +47132).
- V: 128 quads per buffer through EffectNxd_SpriteKindA after sub_1400D42A8 / Math_RotateTranslateVector.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_1403554C4). Callback ids: 27, 33, 88, 94, 100, 129, 159, 176, 179, 182, 185, 188. Larger relative of EffectCb_TubeMesh8x8 (8 columns, 64 quads); this one has 16 columns and 128 quads per buffer.

## Open questions

? Which effects show a cone or a bowl was not checked.
