# EffectCb_ParticleEmitterSpawner

- **Address:** `0x1403569A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ParticleEmitterSpawner(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, SceneUnit_GetFacingQuarter, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the same random particle bursts as the ribbon-trail callback but draws nothing itself; it only moves up to four invisible particles and starts child effect emitters at them each step and when they end.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 652 bytes (4 particle records of 152 bytes plus header), clears each record's live flag and the header counters; state 2.
- V (state 2): every interval, spawns random-direction particles (xorshift word_1408E5FC8, Math_BuildRotationMatrix, Math_RotateTranslateVector, same anchor modes 0x200/0x400/0x600/0xA00), integrates their positions and lifetimes, and when emitter word +26 bits 0xC are set calls EffectEmitter_Spawn each step with child emitter byte +213 at the particle's position; on particle end with word +26 bits 0x3 it spawns a child emitter byte +212.
- V (state 3): frees the buffer through the same two-call delayed free.
- V: nothing itself (no sprite helper is called); the visible work is done by the spawned child emitters.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_1403569A8). Callback ids: 37, 53, 126, 196. Same particle logic as EffectCb_RibbonBurst8x8 / EffectCb_RibbonBurst4x16 / EffectCb_RibbonBurstWithHeads with the drawing part removed (152-byte particle records instead of ribbon buffers).

## Open questions

? Which child effects are spawned depends on data (bytes +212/+213). Collision or ground checks, if any, were not traced.
