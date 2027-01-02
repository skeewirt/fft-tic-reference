# EffectEmitters

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [EffectEmitter_Spawn](../functions/EffectEmitter_Spawn.md), [EffectScript_OpLoadPhysics](../functions/EffectScript_OpLoadPhysics.md), [Effect_TintByNxdScale](../functions/Effect_TintByNxdScale.md), [EffectScript_OpUpdateParticles](../functions/EffectScript_OpUpdateParticles.md), [Effect_RunStateMachine](../functions/Effect_RunStateMachine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Sections 3 and 4 of a battle effect file: the particle emitters and the curves they follow. An emitter spawns particles when a timeline phase, script opcode 0x26 or a parent particle runs it (EffectEmitter_Spawn); most of its values are a start and an end value (or a random range at each) blended by a curve: value = start + curve x (end - start) / 256, the curve read at the phase's frame (0..159). Offsets below count from the record's start (the code's offsets add the 20-byte section header).

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="word0"></a>section 3 + 0 | word0 | `u16` | V | 2 in 392 game files, 1 in 7; no reader found. |
| <a id="emitter_count"></a>section 3 + 2 | emitter_count | `u16` | V | The number of records (2..16 in the game's files); section 3 is 20 + 196 x count bytes in all of them. |
| <a id="gravity"></a>section 3 + 4 | gravity | `s32[3]` | V | Gravity x, y, z (EffectScript_OpLoadPhysics; 4096 = 1.0). |
| <a id="drag"></a>section 3 + 16 | drag | `s32` | V | Drag (EffectScript_OpLoadPhysics, EffectParticle_StepPhysics). |
| <a id="byte0"></a>record +0 | byte0 | `u8` | V | 0 in every game effect; no reader found. |
| <a id="animation"></a>record +1 | animation | `u8` | V | The particle's sprite animation (section 1). |
| <a id="mode"></a>record +2 | mode | `u16` | V | Copied to the particle's +84: bits 12..15 index the particle draw table at 0x140693070 (four entries 0..3, all Effect_TintByNxdScale; stock emitters use only 0 and 2, and indices above 3 read the following tbl_RangeRowMasks bytes as a pointer), 9..11 the anchor (0x200 the tile aimed at, 0x400 the caster, 0x600 the target, 0x800 the parent particle, 0xA00 the map centre, 0xC00 the target's unit with the offset of its scene unit at +0x6C, nothing when the target is a tile; the ribbon callbacks handle only 0x200/0x400/0x600/0xA00), 5..7 the homing point (0x60 the caster, 0x80 the target, 0x40 the map centre, 0xA0 the tile aimed at), 0x2 the sprite turns with its velocity (Effect_TintByNxdScale), 0x100 the spread is a box (EffectEmitter_Spawn). |
| <a id="frames"></a>record +4 | frames | `u8` | V | The frame set of the sprite animation. |
| <a id="byte5"></a>record +5 | byte5 | `u8` | V | 0 in all but one game emitter (119 in the first one of pack file 1190); no reader found. |
| <a id="flags"></a>record +6 | flags | `u16` | V | Copied to the particle's +86: 0x40 colour from the colour curves (Effect_TintByNxdScale), 0x10 the velocity aimed at the emitter point, 0x410 offset, spread, launch vector, force and force change turned with the caster (written for a caster that faces +x), 0x400 alone no velocity (unused), 0x20 how finely the ellipsoid of the spread is rounded, bits 0..1 and 2..3 when the child emitters spawn (on death, every step), bits 8..9 (flags >> 4 & 0x30) a stop radius near the homing point. |
| <a id="curves_a"></a>record +8 | curves_a | `u32` | V | Curve numbers (0 = none, else curve n): bits 0..3 offset, 4..7 spread, 8..11 angles, 12..15 angle random, 16..19 mass, 24..27 weight, 28..31 speed; bits 20..23 are 0 in every game effect. |
| <a id="curves_b"></a>record +12 | curves_b | `u32` | V | Bits 0..3 force, 4..7 force change, 8..11 life, 12..15 homing point, 20..23 count, 24..27 interval, 28..29 homing strength, 30..31 the curve of the homing force's blend (the particle's +77); bits 16..19 are set in some game effects and not read by EffectEmitter_Spawn. |
| <a id="colour_curves"></a>record +16 | colour_curves | `u32` | V | Bits 0..3, 4..7, 8..11: the particle's red, green and blue curves (its +78, +79, +80; nibble n reads the curve at section 4 + 4 + 160 n, by the particle's age); bits 12..31 are 0 in every game effect. |
| <a id="offset"></a>record +20 | offset | `s16[6]` | V | Position offset from the anchor: x y z at the start, x y z at the end. |
| <a id="spread"></a>record +32 | spread | `s16[6]` | V | The half sizes s of the random start places: x y z at the start, at the end. With mode bit 0x100 a box (-s..s per axis); without it the surface of an ellipsoid. |
| <a id="angles"></a>record +44 | angles | `s16[6]` | V | The angles that turn the (0, speed, 0) velocity (4096 = one turn): start, end. |
| <a id="angle_random"></a>record +56 | angle_random | `s16[6]` | V | A random part of the velocity within these values: start, end. |
| <a id="mass"></a>record +68 | mass | `s16[4]` | V | Mass: low, high at the start, low, high at the end. EffectParticle_StepPhysics divides by it unguarded; above 0 in every game emitter. |
| <a id="callback_words_a"></a>record +76 | callback_words_a | `s16[4]` | V | Not read by EffectEmitter_Spawn; the effect callbacks read +76 (code +96) as their own flags (EffectCb_SpiralAtUnit, EffectCb_EventPointEmitters). |
| <a id="weight"></a>record +84 | weight | `s16[4]` | V | How much gravity acts: low, high at the start and at the end. |
| <a id="speed"></a>record +92 | speed | `s16[4]` | V | Speed: low, high at the start and at the end. |
| <a id="force"></a>record +100 | force | `s16[12]` | V | A constant force: x low, x high, y low, y high, z low, z high, at the start, then at the end. |
| <a id="force_change"></a>record +124 | force_change | `s16[12]` | V | The force's change per step, in the same order. |
| <a id="life"></a>record +148 | life | `s16[4]` | V | Life in steps: low, high at the start and at the end (-1 = until the animation holds its last frame). |
| <a id="homing_point"></a>record +156 | homing_point | `s16[6]` | V | Added to the homing point: x y z at the start, at the end. |
| <a id="callback_words_b"></a>record +168 | callback_words_b | `s16[4]` | V | Not read by EffectEmitter_Spawn; 4096 4096 4096 4096 in most game emitters; the effect callbacks read +168 / +170 (code +188 / +190) as a frame window (EffectCb_EventPointEmitters) or halved values (the scroll grid callbacks). |
| <a id="count"></a>record +176 | count | `s16[2]` | V | Particles per spawn: start, end. |
| <a id="interval"></a>record +180 | interval | `s16[2]` | V | Frames between spawns: start, end (it spawns when the phase frame % interval is 0; the modulo is unguarded, so 0 faults the game; above 0 in every game emitter). |
| <a id="homing"></a>record +184 | homing | `s16[4]` | V | Homing strength: low, high at the start and at the end. |
| <a id="children"></a>record +192 | children | `u8[2]` | V | The emitter numbers spawned on the particle's death and at every step (flags bits 0..3 say whether). |
| <a id="bytes194"></a>record +194 | bytes194 | `u8[2]` | V | 0 in all but one game emitter; no reader found. |
| <a id="curve_count"></a>section 4 + 0 | curve_count | `u32` | V | 15 in every game effect. |
| <a id="curves"></a>section 4 + 4 + 160 (n - 1) | curves | `u8[15][160]` | V | Curve n (1..15): one value 0..255 per frame; an emitter value reads curve n at the phase frame % 160, a colour curve at the particle's age. |

## Behavior

- V (data, 399 game files, 3,219 emitters): every section 3 is 20 + 196 x its count word bytes; section 4 is 2,404 bytes.
- V (data, 399 game files, 3,219 emitters): 813 have mode bit 0x100 and 1,097 flag 0x20 (55 both); 67 in 26 files have the flags 0x410 and none has 0x400 alone. No phase that runs an effect callback names an emitter with 0x410.
- V (seen live 2026-12-05, twice): an effect file with a ninth emitter played in battle, the timeline phase that named emitter 8 spawning it as written (three particles every second frame, spread 48 on each axis, two-second life, around the target): once with section 3 rebuilt at a new place before the texture section (header dword 3 pointing at it), once with section 3 grown in place and sections 4..8 and the texture section moved 200 bytes later (their header dwords following). So the game finds every section through its header dword and reads as many records as a phase names.
- V (data): one more emitter (200 bytes) still fits 398 of the 399 game files under the texture section's start limit (the effect heap after it must stay as large as a stock effect's).
- V: the particle draw table at 0x140693070 has four 8-byte entries, all 0x1403845C0 (Effect_TintByNxdScale); 0x140693090 is tbl_RangeRowMasks. EffectScript_OpUpdateParticles indexes it with (particle +84 >> 12) without a mask, so mode nibbles 4..15 have no draw routine (they would call table data); across the 401 game effect files the nibble is 0 in 2,672 emitters and 2 in 555.
- V (ribbon callbacks): emitter records are also read by the EffectCb_RibbonBurst* callbacks, which repurpose several fields: record +76 words96[0] sets sprite blend/flag bytes, +78 words96[1] picks the ease row (tbl_EaseCurvesSetA/F), +84 weight[0] scales the camera-axis corner offset, +100/+104 (force x/y low words) are the U/V texture bases, +168 words188[0] is the U span, +170 words188[1] is the ribbon width, and the even force_change words +124/+128/+132 blended to +136/+140/+144 set the random jitter of the trail base around homing_point (+156..166).

## Open questions

? who reads word0 and the spare curve bits.
