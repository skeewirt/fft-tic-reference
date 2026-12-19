# EffectLayersPlayTheEffectFileSequences

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites, the effect layers 2 and 3)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md), [HeldItemSequences_Parse](../functions/HeldItemSequences_Parse.md), [HeldItemFrames_Parse](../functions/HeldItemFrames_Parse.md), [g_EffectSpriteTables](../globals/g_EffectSpriteTables.md), [tbl_SpritePieceAngles](../globals/tbl_SpritePieceAngles.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Sprite layers 2 and 3 of every battle unit (scene unit +0x288 and +0x2D0) read the effect tables, g_EffectSpriteTables: the frames of fftpack/unit/battle_eff1_shp.bin and the 26 sequences of battle_eff1_seq.bin, drawn from page 8 (the effect pictures). A body sequence starts one with 0xFF 0xF2 2 n; EquipSprite_BuildPieces plays it. A frame record turns its pieces by one of 26 angles up to 1877 of 4096; the layer's piece list itself takes any angle.

## Behavior

- V (code read 2026-12-19): SceneUnit_BuildFromQueueEntry gives layer 1 the frame and sequence tables of g_HeldItemSpriteTables by the sprite's attribute row and layers 2 and 3 the two tables of g_EffectSpriteTables, with mode 2 (state +2 = r12 + 2) for those two.
- V (data, 2026-12-19): battle_eff1_seq.bin holds sequences 0..25 (the other 230 offsets are 0xFFFFFFFF); the type bases of battle_eff1_shp.bin are 0 for types 0, 1, 13, 14, 19, 20 and 22..31, 18 for 2..5, 7 and 8, 36 for 6 and 9, 54, 72, 90 for 10..12, 108 for 15 and 16, 144 for 17, 126 for 18 and 162 for 21; every frame's flag byte is 0x21.
- V (data, 2026-12-19): stock effect sequence 0 is frames 0, 1, 2 for 2 ticks each, then 0xFF 0xFE (the layer goes off).
- V (seen live 2026-12-19): in battle the 32 type-base words at 0x140D35B50 were those of battle_eff1_shp.bin, so that file is the one in g_EffectSpriteTables.
- V (data, 2026-12-19): every frame of the held-item files battle_wep1_shp.bin and battle_wep2_shp.bin has flag byte 0x00 (the effect frames 0x21). Seen live: a frame of the held-item layer (layer 1, mode 1) built with 0x21 drew as a dark bar where the same frame with 0x00 drew the unit's sword.
- V (seen live 2026-12-19): a plain sword Attack plays body sequence 128 (front view) and starts layers 1 and 2 on sequence 0 each; layer 2 stayed on for about a tenth of a second.
- V (seen live 2026-12-19): bit 0x02 of the body layer's word +24 (the bit 0xFF 0xEC flips) set in memory on a standing unit mirrored it: facing down-right before, down-left after; clearing it turned the unit back.
- V (code read 2026-12-19): a frame record's angle is the index in its byte 0 >> 3 into tbl_SpritePieceAngles (26 values from 0 to 1877), written into the list at each frame; the list's own angle word (+12) is what the draw uses.
- V (seen live 2026-12-19): with a layer 2 list written in memory (one piece, page word 0x28, the unit's palette), its active word 1 and its counter 0, the piece was drawn every frame and turned about the unit's ground point by the angle word written: 40 pixels above the ground point at 0, beside the feet at 1024 (a mirrored unit).

## Notes

Our name. Sequence player: EquipSprite_BuildPieces.

## Open questions

? what battle_eff2_seq.bin / battle_eff2_shp.bin are loaded for (the look loader reads only eff1 into g_EffectSpriteTables); ? what the game uses layer 3 for; ? what the layer bit 0x04 of word +24 (0xFF 0xEB) changes on screen; ? whether 0xFF 0xEC in a body sequence mirrors the body the same way (seen only by a write in memory).
