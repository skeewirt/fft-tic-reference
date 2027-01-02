# EffectCb_RibbonBurst4x16

- **Address:** `0x1403523D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurst4x16(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, SceneUnit_GetFacingQuarter, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_1403553B4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Same ribbon-trail callback design as EffectCb_RibbonBurst8x8 but with four particles leaving 16-segment ribbons over a 17-point ring.

## Behavior

- V: callback state machine on ctx +38 + slot (1 setup, 2 per frame, 3 two-call free); buffer pointer at ctx +256 + 8*slot; only slots 0..3 exist (same context layout as the 8x8 variant).
- V (state 1): allocates 24240 bytes (0x5EB0) with sub_14038DBDC and initialises 4 particle records of 6048 bytes at buffer +8: two draw buffers of 16 quads of 184 bytes at record +40, a 17-point ring of 3-short points at record +5928, age +6030, life +6032, active +6034, phase +6038, timer +6040. Quad fields are initialised as in EffectCb_RibbonBurst8x8 (type 42, blend byte and word +34 from emitter word +76, etc.); state 2.
- V (state 2): same spawn and motion logic as EffectCb_RibbonBurst8x8: interval = record +180/+182 blended by curves_b nibble 24..27, count = record +176/+178 by nibble 20..23, at phase frame % 160; up to 4 live particles; anchor from record +2 bits 9..11 (0x200 map tile, 0x400 caster, 0x600 target, 0xA00 map centre; 0x800 and scene-unit values not handled); offset/spread/angles/angle_random/speed curves as in the 8x8 variant; trail base from homing_point record +156..166 plus homing anchor bits 0xE0 and force_change even-word jitter; flags 0x10 aim at the anchor point, 0x40 colour curves, 0x410 spread and launch vector turned with the caster, 0x400 alone no velocity, bits 0..3 child emitters (+192/+193); constant velocity record +8/+12/+16 added to position +24/+28/+32; ring index = age % 17; while age <= life a point slides from current position towards base with the same cosine formula; after life it becomes the base and the trail shrinks over 16 frames (remaining points = life - age + 16).
- V (state 2, draw): 16 quads per particle. Width = record +170; segment angle from sub_1403553B4; U starts at record +100 and advances record +168 / 16 per segment; V = record +104 + width*phase spans width. Ease row = record +78 in tbl_EaseCurvesSetF (17 values 0..4096 a row); colour curves from record +16 sampled at age (or 128 each without flag 0x40); special projection mode uses float corners and the -4*record +84 camera offset via sub_1400D3EEC/sub_1400D4324; EffectNxd_SpriteKindA links each quad into the ordering table by depth.
- V (state 3): two-call delayed free flag at buffer +24232.
- V (data): callback ids 23, 114, 120, 150, 153, 156, 162, 165. Stock effects: 70, 403, 412, 461, 462, 463, 465, 466 (the last five have no stock ability effect_number or anim_effect entry).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Name is ours (was sub_1403523D4). Read in full. Crosscheck: the scene-unit anchor value is not a literal in the body; the switch case list (0x200/0x400/0x600/0xA00) omits it and sends it to default. Differences from EffectCb_RibbonBurst8x8 (V): allocation 24240 vs 24496; 4 records of 6048 bytes vs 8 of 3056; 17-point ring at +5928 vs 9 at +2984; 16 quads per record vs 8; tbl_EaseCurvesSetF vs tbl_EaseCurvesSetA; sub_1403553B4 vs sub_14034B8E4; 16-frame shrink after life vs 8.

## Open questions

? as for EffectCb_RibbonBurst8x8.
