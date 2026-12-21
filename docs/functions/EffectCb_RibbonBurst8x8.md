# EffectCb_RibbonBurst8x8

- **Address:** `0x140348924`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_RibbonBurst8x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, sub_140272AA8, Math_BuildRotationMatrix, EffectAnchor_GetPoint, BattleMap_GetTileRecord, Math_RotateTranslateVector, sub_140274B34, EffectEmitter_Spawn, sub_1400D2FA4, sub_14034B8E4, sub_1400D3EEC, sub_1400D4324, EffectNxd_SpriteKindA, atan2f, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Throws up to eight randomly aimed particles from a point and draws each one as a nine-point camera-facing ribbon trail, optionally starting child effect emitters along the way.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees any old per-slot buffer, allocates 24496 bytes with sub_14038DBDC, and initialises 8 particle records of 3056 bytes. Each record holds two draw buffers of 8 sprite records of 184 bytes (so 128 sprite records in all); every sprite record is set to type 42, colour words -1, flag 31488, and a blend byte and flag word built from emitter word +96 (bit 1 chooses 62/60-style value 0x3C or 0x3E, bits 0-1 choose 0x86 + 32 x (bits 0-1)). Header counters (+0 buffer toggle, +4 live-particle count, +24476..+24484 position scratch) are zeroed. Sets the slot state byte to 2.
- I (state 2): on the frames where (age - 1) is a multiple of the interval (emitter +200/+202 blended by curve nibble +32>>24) it spawns a burst of particles (count from emitter +196/+198 blended by curve nibble +32>>20), at most 8 live at once (live count at buffer +4 compared with 8). A free particle record is found by scanning the record flag word. Each particle gets a start position (emitter +40..+50 blended by curve nibble +28 &0xF, plus an anchor offset chosen by the bits 0xE00 of emitter word +22: tile cursor, anchor point of the caster, anchor point of the target, or map-size relative) and a velocity. Direction and speed come from the global xorshift128 random generator word_1408E5FC8 (V) and from the emitter flag bits 0x410 of word +26 (several modes: random direction on a cone/sphere using Math_BuildRotationMatrix, aim at the target, or a random jitter around a base angle). Every step each particle moves, takes a gravity-like acceleration, and writes its position into a ring of nine 3-short points (at record +1492); after its lifetime (record +3040) is over the ring is replaced by an eased fall-off. If emitter word +26 has bits 0xC set a child emitter (emitter byte +213) is started each step with EffectEmitter_Spawn; when the particle ends a child emitter (byte +212) is started. State 3 frees it.
- V (state 3): if the buffer exists, the first call sets a flag at buffer +24488; the next call calls EffectHeap_Free, clears the pointer and sets the state byte to 0 (a two-call delayed free).
- V: for each live particle it builds a nine-point ribbon in the particle's draw buffer (two sprite quads per segment, 8 segments), widens it with tbl_EaseCurvesSetA and a rotation from sub_14034B8E4 (camera-facing angle), projects points with sub_1400D3EEC/sub_1400D4324 after sub_1400D2FA4 sets up the projection, then calls EffectNxd_SpriteKindA on each sprite record and links it into the ordering table at qword_140DE2BC8+1769640 indexed by depth (clamped to 383). The two draw buffers alternate every frame (*buffer = 1 - *buffer).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_140348924). Callback ids: 1, 72, 91, 93, 96, 98, 113, 118. Near-copy of EffectCb_RibbonBurst4x16 (same callees, same state structure). It has 8 particle records with an 8-segment ribbon each (buffer 24496 bytes, ease table tbl_EaseCurvesSetA, helper sub_14034B8E4); EffectCb_RibbonBurst4x16 has 4 records with 16-segment ribbons (24240 bytes, tbl_EaseCurvesSetF, helper sub_1403553B4). EffectCb_RibbonBurstWithHeads is a larger sibling (see there).

## Open questions

? The exact formula of each emission mode (cone angles) was not traced. The meaning of the head sprite records beyond the ribbon is not settled. The effect of the pause/step bits for bit value 4 versus 1 is only inferred.
