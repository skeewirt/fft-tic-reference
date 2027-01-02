# EffectEmitter_Spawn

- **Address:** `0x1403847D8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64 EffectEmitter_Spawn(int16 ctx, int t, int emitter, EffectParticle *parent)`
- **Callers:** EffectScript_RunEmitterTracks, EffectScript_OpUpdateParticles (child emitters), sub_14031B964, EffectScript_RunTargetEmitterTrack and the sub_14034xxx special renderers
- **Callees:** EffectAnchor_GetPoint, SceneUnit_GetFacingQuarter, SceneObject_FindBySlot, Math_BuildRotationMatrix, Math_RotateTranslateVector, sub_140274B34, sub_140387AD4, BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Spawns the particles of one effect emitter at time t: count, position, velocity, mass, forces, life, homing and children from its 196-byte record.

## Behavior

- V: record = section 3 + 196 * emitter; offsets below are the code's (they include the 20-byte section header). A value pair (a, b) is a + curve * (b - a) / 256 with curve c = a byte of section 4 at 4 + 160 (c - 1) + t % 160 (c = 0: a alone).
- V: it spawns only when t % interval (+200 -> +202, curve +35 & 15) is 0, then count particles (+196 -> +198, curve +32 >> 20 & 15); each gets sprite animation +21 of section 1 and frame set +24 (EffectSprite_StepAnimation).
- V: position = anchor (+22 & 0xE00: 0x200 the tile aimed at (EffectRequest tile_x, tile_layer, tile_y), 0x400 the caster, 0x600 the current target, 0x800 the parent particle, 0xA00 the map centre, 0xC00 the unit of the current target: its point plus the words +0x6C / +0x6E / +0x70 of its scene unit, nothing at all when the target is a tile) + offset (+40 xyz -> +46, curve +28 & 15) + spread (s = +52 xyz -> +58, curve +28 >> 4 & 15).
- V (2027-01-02, code, and the function run outside the game on made-up records): the spread has two shapes. With +22 bit 0x100 each axis gets its own random value in -s..s: a box. Without it the point lies on the surface of the ellipsoid with the half axes s: a vector (r, 0, 0) is turned by three random angles, multiplied by s and divided by r again. With +26 bit 0x20 r is the largest of the three sizes; without it r is random in -largest..largest, which changes only the rounding: the smaller r, the coarser the steps, and r = 0 gives the centre (sizes of 48: eight points of ten between 0.94 and 1.04 of the way to the surface, 1 in 78 at the centre; sizes of 8: 1 in 13 at the centre). No setting fills the inside evenly.
- V: velocity by +26 & 0x410: 0x400 alone writes none (the particle keeps what its record held before; no game emitter uses it); 0x10 = toward the emitter point at a speed random in +112..+114 (-> +116 / +118, curve +28 >> 28); 0 and 0x410 = a vector (0, speed, 0) turned by angles +64 xyz (-> +70, curve +28 >> 8) plus a random part within +76 xyz (-> +82, curve +28 >> 12; half the start value without a curve), 4096 = one turn; both are multiplied by 8 into the 12-bit velocity.
- V (2027-01-02, code, and run outside the game for the four facings): +26 & 0x410 = 0x410 turns the emitter with the caster: (SceneUnit_GetFacingQuarter of the caster + 1) & 3 quarter turns around the vertical axis, so a record is written for a caster that faces +x and its x axis points the way the caster faces. Turned: the offset, the spread, the launch vector (after its own angles), the force and the force change; not turned: the homing point.
- V (code): the turn is built only when the caster is a unit, but applied in any case: with a tile as the caster the function uses a matrix it never filled (run outside the game, the result followed what the stack held before).
- V: mass +16 = random +88..+90 (-> +92 / +94, curve +28 >> 16); weight +18 = random +104..+106 (-> +108 / +110, curve +28 >> 24); force +44 = random between (+120, +124, +128) and (+122, +126, +130) (-> +132.., curve +32 & 15); force change +56 = random between (+144, +148, +152) and (+146, +150, +154) (-> +156.., curve +32 >> 4); life +74 = random +168..+170 (-> +172 / +174, curve +32 >> 8; -1 = until the animation ends).
- V: homing point +68 = by +22 & 0xE0 (0x60 the caster, 0x80 the target, 0x40 the map centre, 0xA0 the tile aimed at, 0 / 0x20 fixed; 0xC0 and 0xE0 leave it unwritten) + (+176 xyz -> +182, curve +32 >> 12); homing strength +82 = random +204..+206 (-> +208 / +210, curve +32 >> 28 & 3); particle curve +77 = +32 >> 30; children: +212 on death, +213 every step (+26 & 3, & 0xC say when).
- V: the caster and target points come from EffectAnchor_GetPoint: a unit's scene position, or a tile as (28 x + 14, -12 height, 28 z + 14).
- V (data): every stock emitter record decodes by these rules; simulated, Blood Drain (effect 210: 10 emitters over 105 frames; effect 335: 5 emitters over 64 frames) shows droplets at the target and blood carried to the caster.
- V: it copies record +2 (code +22) to the particle's +84 and record +6 (code +26) to its +86, and the three low nibbles of record +16 (code +36) to the particle's +78 / +79 / +80 (its red, green and blue curves, read by Effect_TintByNxdScale) next to +77 (code +32 >> 30); the child bytes (code +212 / +213) are emitter numbers, as the particle hands them to this function.
- V: not read here: code +20, +25, +96..+103, +188..+195, +214, +215 and the nibbles +28 bits 20..23, +32 bits 16..19, +36 bits 12..31; the effect callbacks read +96 and +188 / +190 with their own meanings (format EffectEmitters).
- V (seen live 2026-12-05): an emitter added as a ninth record spawned in battle as its record says, with section 3 at a new place and with section 3 grown in place (the later sections moved).
- V (2026-12-26): each particle is taken from the free list 0x141D3B5F0 (512 particles for the whole effect, EffectPools_Init). There is no way out when that is empty: the loop goes on with address 0 and reads the sprite node's pointer at +96 from it.

## State touched

- Calls: [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Called by: [EffectCb_EventPointEmitters](EffectCb_EventPointEmitters.md), [EffectCb_EventPointEmitters3](EffectCb_EventPointEmitters3.md), [EffectCb_ParticleEmitterSpawner](EffectCb_ParticleEmitterSpawner.md), [EffectCb_RibbonBurst4x16](EffectCb_RibbonBurst4x16.md), [EffectCb_RibbonBurst8x8](EffectCb_RibbonBurst8x8.md), [EffectCb_RibbonBurstWithHeads](EffectCb_RibbonBurstWithHeads.md), [EffectScript_OpSpawnEmitter](EffectScript_OpSpawnEmitter.md), [EffectScript_OpUpdateParticles](EffectScript_OpUpdateParticles.md), [EffectScript_RunEmitterTracks](EffectScript_RunEmitterTracks.md), [EffectScript_RunTargetEmitterTrack](EffectScript_RunTargetEmitterTrack.md)
- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md)
- Reads file formats: [EffectAnimations](../formats/EffectAnimations.md), [EffectEmitters](../formats/EffectEmitters.md), [EffectFrameSets](../formats/EffectFrameSets.md)

## Notes

Name is ours (was sub_1403847D8). The random numbers come from the game xorshift state (xmmword_1408E5FC8).

## Open questions

? whether a game effect ever runs with a tile as its caster; ? the flag 0x1040; ? the curve rate for the spawner (t is the phase time).
