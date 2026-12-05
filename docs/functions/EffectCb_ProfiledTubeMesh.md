# EffectCb_ProfiledTubeMesh

- **Address:** `0x140350DE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ProfiledTubeMesh(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** memset, EffectHeap_Free, EffectAnchor_GetPoint, BattleMap_GetTileRecord, sub_1400D42A8, sub_1400D2FA4, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a spinning column-like 3D mesh whose radius along its height follows a fixed profile table, mirrored above and below the middle, with scrolling texture and eased colour.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 23584 bytes and initialises 2 x 64 sprite records of 184 bytes (same layout as EffectCb_TubeMesh8x8).
- V (state 2): anchor handling as in the family (cases 0x400, 0x600, 0xA00 through EffectAnchor_GetPoint, BattleMap_GetTileRecord and g_BattleMapSize). Blends position, UV scroll (buffer +23562 wraps by emitter +52/+54 << 8), radius growth (buffer +23564 accumulates emitter +144..+160) and spin angle (buffer +23560 advances by emitter +112..+116). Builds 5 rings of 4 vertex pairs, each ring's radius taken from the 5-entry profile table unk_14071EDB0 multiplied by the current radius, mirrored with negated values for the opposite half and for a second set of vertices (y negated). Places quads with sub_1400D42A8 (special mode) or Math_RotateTranslateVector, then writes colours (tbl_EaseCurvesSetA, dword_14071EA60 rows times colour curves), and links sprites via EffectNxd_SpriteKindA in the ordering table.
- V (state 3): two-call delayed free.
- V: 64 quads per buffer, sprite records through EffectNxd_SpriteKindA and sub_1400D42A8 / Math_RotateTranslateVector, linked by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_140350DE4). Callback ids: 21, 92, 95, 106. Same buffer size and helpers as EffectCb_TubeMesh8x8; differs by the fixed 5-ring profile table and the mirrored vertices instead of 9 rings of 8.

## Open questions

? The values of unk_14071EDB0 were not read, so the exact outline is not stated.
