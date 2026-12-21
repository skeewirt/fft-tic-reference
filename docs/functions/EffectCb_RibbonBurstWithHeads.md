# EffectCb_RibbonBurstWithHeads

- **Address:** `0x140358CCC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurstWithHeads(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, sub_140272AA8, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_1403553B4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_1400B458C, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A larger variant of the ribbon-trail particle burst with eight particles, 16-segment ribbons and extra head sprites for each particle.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 48048 bytes: 8 particle records (outer 8) of 8 inner groups each, 2 draw buffers per particle (about 6000 bytes per particle), each sprite record initialised as in the family; header counters zeroed; state 2.
- I (state 2): same spawn and motion logic as EffectCb_RibbonBurst8x8 (xorshift word_1408E5FC8, anchor modes, emission modes, position ring per particle). Draws per particle a ribbon (tbl_EaseCurvesSetA, helper sub_1403553B4) and additional head sprites at a fixed ordering-table slot (offset 64, i.e. depth 16) with sub_1400D4324 and EffectNxd_SpriteKindA (8 sprite calls). It uses sub_1400B458C(g_PauseManager, 3) as the pause test before the end-of-particle child spawn (byte +212).
- V (state 3): two-call delayed free.
- V: ribbon sprite quads and head sprites through EffectNxd_SpriteKindA; the head sprites are inserted at a fixed ordering-table slot.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_140358CCC). Callback ids: 101, 102, 103, 108, 112, 131. Larger sibling of EffectCb_RibbonBurst8x8 and EffectCb_RibbonBurst4x16 (same callees, same structure).

## Open questions

? The exact record counts per particle (the allocation is about 8 x 6000 bytes) and what the head sprites look like were not decoded; the pause query sub_1400B458C(â€¦, 3) was not decompiled.
