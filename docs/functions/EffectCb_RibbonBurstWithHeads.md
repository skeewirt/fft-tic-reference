# EffectCb_RibbonBurstWithHeads

- **Address:** `0x140358CCC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurstWithHeads(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, SceneUnit_GetFacingQuarter, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_1403553B4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_1400B458C, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ribbon-trail callback with eight particles and nine-point trails that draws two layered quads per segment; in the special projection mode both layers are linked at the fixed ordering-table bucket 16 (drawn in front).

## Behavior

- V: callback state machine on ctx +38 + slot (1 setup, 2 per frame, 3 two-call free); buffer pointer at ctx +256 + 8*slot; slots 0..3 only.
- V (state 1): allocates 48048 bytes (0xBBB0) with sub_14038DBDC and initialises 8 particle records of 6000 bytes at buffer +8: 32 quad records of 184 bytes per particle (two frame buffers x two layers x 8 segments), a nine-point ring at record +5928, age +5982, life +5984, active +5986, phase +5990, timer +5992. Quads are initialised as in the 8x8 variant; state 2.
- V (state 2): same spawn, anchor, motion and colour rules as EffectCb_RibbonBurst8x8: interval/count curves, anchor 0x200/0x400/0x600/0xA00 only (the parent-particle and scene-unit values are not handled), offset/spread/angles/angle_random/speed, homing_point-based base with homing anchor bits 0xE0 and force_change even-word jitter, flags 0x10 aim / 0x40 colour / 0x410 turned with the caster / child emit bits, constant velocity, 9-point ring (age % 9, cosine slide to base, 8-frame shrink after life). Uses tbl_EaseCurvesSetA (ease row record +78), width record +170, U span record +168, U base record +100, V base record +104, weight[0] record +84 camera offset, and sub_1403553B4 for segment angle.
- V (state 2, draw): two quads per segment. The second quad uses a width vector with both components increased by 1.0. In the special projection mode (dword_142E7FC98 != 0 and unk_142E7FAFC == 1) every quad is linked at fixed ordering-table bucket 16 (offset 64) instead of by depth; in the normal path both quads are linked by depth. Quad records go through sub_1400D2FA4, sub_1400D3EEC, sub_1400D4324 and EffectNxd_SpriteKindA. The pause test before the death child emitter is sub_1400B458C(g_PauseManager, 3), i.e. the pause flag bit 3 (0x8 at manager +24).
- V (state 3): two-call delayed free flag at buffer +48040.
- V (data): callback ids 101, 102, 103, 108, 112, 131. Stock effects: 376, 381, 382, 384, 401, 453 (453 has no stock ability effect_number or anim_effect entry).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Name is ours (was sub_140358CCC). Read in full. Crosscheck: the scene-unit anchor value is not a literal in the body; the switch case list (0x200/0x400/0x600/0xA00) omits it and sends it to default. Earlier reading called the second layer 'head sprites'; the code shows a second, slightly wider quad for every ribbon segment, not a separate head sprite. Larger sibling of EffectCb_RibbonBurst8x8 and EffectCb_RibbonBurst4x16.

## Open questions

? why the special projection mode forces every ribbon quad into bucket 16; ? what sprite byte +15 and the unread quad fields mean.
