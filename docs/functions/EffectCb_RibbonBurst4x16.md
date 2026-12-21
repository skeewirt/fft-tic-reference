# EffectCb_RibbonBurst4x16

- **Address:** `0x1403523D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurst4x16(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, sub_140272AA8, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_1403553B4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Same as the 8-particle ribbon-trail burst but with four particles that leave longer 16-segment ribbons.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 24240 bytes and initialises 4 particle records, each with two draw buffers of 16 sprite records of 184 bytes (record stride 6048 bytes, inner loop count 16, outer 4); header counters zeroed; state 2.
- I (state 2): same spawn logic as EffectCb_RibbonBurst8x8: every interval (emitter +200/+202) a burst (count +196/+198) is spawned from xorshift random words, up to the live-particle limit, with the same anchor modes and emission modes (flag bits 0x410), each particle keeps a position ring and draws a ribbon (here 16 segments, ease table tbl_EaseCurvesSetF) and starts child emitters (bytes +212, +213).
- V (state 3): two-call delayed free (flag at buffer +24232).
- V: ribbon sprite quads through EffectNxd_SpriteKindA with projection helpers sub_1400D3EEC and sub_1400D4324, ordering table by depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_1403523D4). Callback ids: 23, 114, 120, 150, 153, 156, 162, 165. Near-copy of EffectCb_RibbonBurst8x8. Differences (V): allocation 24240 vs 24496 bytes; 4 particle records of 16-quad ribbons vs 8 records of 8-quad ribbons; tbl_EaseCurvesSetF vs tbl_EaseCurvesSetA; sub_1403553B4 vs sub_14034B8E4; the remaining logic is the same.

## Open questions

? As for EffectCb_RibbonBurst8x8.
