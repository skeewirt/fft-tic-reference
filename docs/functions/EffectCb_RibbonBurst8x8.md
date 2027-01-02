# EffectCb_RibbonBurst8x8

- **Address:** `0x140348924`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurst8x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, SceneUnit_GetFacingQuarter, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_14034B8E4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Throws up to eight ribbon particles from an anchor point and draws each as one camera-facing quad per segment along a nine-point trail whose colour follows the emitter's colour curves and an ease row.

## Behavior

- V: an effect callback (tbl_EffectCallbacks entry, attached by effect script opcode 0x06 or a timeline phase word) runs a state machine on the script context's per-slot state byte (ctx +38 + slot); state 1 sets up, 2 runs each frame, 3 frees with a two-call delayed free. The buffer pointer is held at ctx +256 + 8*slot (312-byte context at 0x141D33110 + 312*ctx). The context allocates four slots (state bytes +38..+41, function pointers +224..+255, data pointers +256..+287); stock effects use slots 0..3.
- V (state 1): frees any old buffer, allocates 24496 bytes (0x5FB0) with sub_14038DBDC and stores it; zeroes the 8-byte header (buffer +0 draw-buffer toggle, +4 live count) and the scratch words +24476..+24484. Initialises 8 particle records of 3056 bytes at buffer +8: each has two draw buffers of 8 quad records of 184 bytes at record +40, a nine-point ring of 3-short points at record +2984, age +3038, life +3040, active +3042, phase counter +3046, timer +3048. Every quad is set to type 42 (+10), qwords 0 and 255 (+60/+68), dwords -1 (+76..+120), zero words/bytes (+172/+174/+176), blend byte +15 = 0x3E when bit 2 of emitter word +76 is clear (see-through) else 0x3C, word +34 = 0x86 + 32*(emitter word +76 & 3), word +22 = 31488. Sets state 2.
- V (state 2, spawn): when (frame - 1) % interval == 0 with interval = emitter record +180/+182 blended by curves_b nibble 24..27 and count = record +176/+178 blended by curves_b nibble 20..23 (curves read at phase frame % 160), spawns up to 8 live particles. Reads the emitter record through g_EffectEmitters (record offsets below; the code adds the 20-byte section header): anchor from record +2 bits 9..11 = 0x200 the tile aimed at (tile x/z * 28 + 14, y from the tile height), 0x400 caster, 0x600 target (target index ctx +42), 0xA00 map centre (+14 * map size), or none. 0x800 the parent-particle and scene-unit values are NOT handled and fall through with no anchor offset. EffectAnchor_GetPoint reads the caster/target position only when a particle spawns.
- V (state 2, spawn data): offset x/y/z record +20/+22/+24 blended to +26/+28/+30 by curves_a nibble 0..3; spread record +32..42 by nibble 4..7 (randomised with xorshift128 xmmword_1408E5FC8 and Math_BuildRotationMatrix); angles record +44..54 by nibble 8..11; angle_random record +56..66 by nibble 12..15; speed record +92..98 by nibble 28..31. The trail base point is record +156..166 (homing_point) blended by curves_b nibble 12..15, moved by homing anchor bits record +2 bits 5..7 (0x40 map centre, 0x60 caster, 0x80 target, 0xA0 the tile aimed at), then offset by a random vector scaled by the three even force_change words record +124, +128, +132 blended to +136, +140, +144 by curves_b nibble 4..7. flags record +6: 0x40 colour from colour_curves record +16 nibbles 0..3/4..7/8..11; 0x10 aims the velocity at the spawn anchor point; other values build velocity from angles, angle_random and random speed; 0x410 turns the spread and the launch vector (not the offset) with the caster, as EffectEmitter_Spawn does; 0x400 alone writes no velocity; the spread lies on the surface of its ellipsoid (record +2 bit 0x100 and record +6 bit 0x20 are not read); bits 0..1 spawn child emitter record +192 on death, bits 2..3 spawn child emitter record +193 every step. Velocity is stored times 8 in record +8/+12/+16 (12-bit fixed point). life = random between record +148/+150 blended to +152/+154 by curves_b nibble 8..11, stored at +3040; age +3038 = 0; active +3042 = 1; phase +3046 = 0; timer +3048 = record +110; all nine ring points +2984 are set to the current position record +24/+28/+32.
- V (state 2, per frame): when not paused and dword_1407B0758 bit 0 is set, position record +24/+28/+32 += velocity record +8/+12/+16 (constant velocity; no acceleration). Age increments (stored +3038) and ring index = age % 9. While age <= life the new ring point = current position + (base - current position) * (4096 - cos((age << 11) / life)) / 8192, so each stored point slides from the current position towards the fixed base over the particle's life; once age > life the ring point is the base and the drawn trail shrinks over 8 further frames (remaining points = life - age + 8, clamped 0..8). Draws one 184-byte quad per segment (8 quads), not two.
- V (state 2, draw): segment half-width vector uses width = emitter record +170; segment angle comes from sub_14034B8E4 (camera-facing angle between consecutive ring points). sub_1400D2FA4 sets up the projection; sub_1400D3EEC projects the width vector and sub_1400D4324 offsets quad corners. Texture coordinates: U starts at record +100 and advances record +168 / 8 per segment; V starts at record +104 + width*phase and spans width. Per-corner RGB = ease value * colour curve value >> 12; the ease row is record +78 (callback word words96[1]) in tbl_EaseCurvesSetA (9 values 0..4096 a row); colour curves are sampled at particle age, or 128 each when flag 0x40 is clear. In the special projection mode (dword_142E7FC98 != 0 and unk_142E7FAFC == 1) corners are floats at +124..+168 and are offset by -4 * record +84 (weight[0]) times a camera axis (sub_1400D4324); otherwise 16-bit screen corners are used. EffectNxd_SpriteKindA is called per quad and each is linked into the ordering table at qword_140DE2BC8+1769640 at depth clamped 4..383. Draw buffers alternate every frame (*buffer = 1 - *buffer).
- V (state 3): first call sets the delayed-free flag at buffer +24488; second call calls EffectHeap_Free, clears the slot pointer and sets state 0.
- V (data): callback ids 1, 72, 91, 93, 96, 98, 113, 118. Stock effects that attach it: 242, 317, 336, 355, 371, 402, 409 (id 1 is attached by no stock effect).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Name is ours (was sub_140348924). Read in full. Crosscheck: the scene-unit anchor value is not a literal in the body; the switch case list (0x200/0x400/0x600/0xA00) omits it and sends it to default. Near-copy of EffectCb_RibbonBurst4x16 (4 records, 16 segments, buffer 24240, tbl_EaseCurvesSetF, sub_1403553B4) and sibling of EffectCb_RibbonBurstWithHeads. The emitter record words are repurposed as texture/colour parameters (force words as U/V base, force_change even words as base jitter, words188 as U span and width, words96[1] as ease row).

## Open questions

? what sprite byte +15 and the remaining unread quad fields mean; ? why several stock effects with flag 0x40 only show the trail through children or other emitters.
