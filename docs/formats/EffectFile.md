# EffectFile

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [EventDataLoad_Poll](../functions/EventDataLoad_Poll.md), [Effect_RunStateMachine](../functions/Effect_RunStateMachine.md), [EffectScript_Run](../functions/EffectScript_Run.md), [EffectScript_OpRunTimeline](../functions/EffectScript_OpRunTimeline.md), [HdLayer_BuildTextures](../functions/HdLayer_BuildTextures.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One battle effect: a header of 10 dword offsets, nine sections the effect code reads, and the texture section last (two palette banks and a 4-bit picture). One file is loaded at a time into one buffer and its texture is copied into the emulated video page; the Enhanced drawing of an effect without its own HD texture uses those palettes and that picture (seen live).

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="header"></a>+0 | header | `u32[10]` | V | Offsets from the file start of sections 0..9; dword 0 is 40 (the header's own size). An offset of 0 marks an absent section (section 5 in the Potion's file). |
| <a id="frame_sets"></a>section 0 | frame_sets | `u32 count, then tables and frames` | V | The frame sets of the effect's sprites (format EffectFrameSets): each frame a list of pieces cut from the picture; read from + 4 (g_EffectFrameSets). |
| <a id="animations"></a>section 1 | animations | `u32 count, then scripts` | V | The sprite animations (format EffectAnimations): scripts that step a sprite through the frames of its set; read from + 4 (g_EffectAnimations). |
| <a id="script"></a>section 2 | script | `u16[]` | V | The effect script run by EffectScript_Run (registry EffectScriptOpcodes); its child scripts share the same base and their offsets count from the section start. |
| <a id="emitters"></a>section 3 | emitters | `20-byte header, then 196-byte records` | V | The particle emitters (format EffectEmitters): a word with no reader found, the emitter count, gravity and drag, then one 196-byte record per emitter (EffectEmitter_Spawn). |
| <a id="curves"></a>section 4 | curves | `u32 count, then u8[15][160]` | V | The 15 curves the emitter values and the particle colours follow (format EffectEmitters); 2,404 bytes in every game effect. |
| <a id="frame_nibbles"></a>section 5 | frame_nibbles | `u4[]` | V | One value per frame, two per byte (the even frame in the low nibble): with section 6 flag 0x40 the main timeline writes values 1..9 from +300 into dword_141856714, with flag 0x20 the per-target timeline does from +0. Absent (offset 0) in some files. |
| <a id="sound_slots"></a>section 6 | sound_slots | `bytes` | V | Byte +0 flags (0x20, 0x40: section 5), byte +4, then the sound slots at +8 + 4 s (format EffectSoundTracks); 24 bytes in 397 game effects, absent (offset 0) in 2. |
| <a id="timeline"></a>section 7 | timeline | `6280 bytes` | V | The timeline: header words, the main timeline's tracks, run by script opcode 0x28, the lead-in and closing tracks of the per-target timeline (opcode 0x29) and the camera keys (format EffectTimeline). 6,280 bytes in every game effect. |
| <a id="sound_cue_base"></a>section 8 | sound_cue_base | `bytes` | V | The u16 at +10 is the sound cue base (format EffectSoundTracks); the section's size varies from file to file. |
| <a id="palette_bank_12"></a>section 9 + 0 | palette_bank_12 | `u16[16][16]` | V | 16 palettes of 16 colours (15-bit colour, bit 15 the semi-transparency bit, 0x0000 transparent), copied to palette bank 12. |
| <a id="palette_bank_13"></a>section 9 + 512 | palette_bank_13 | `u16[16][16]` | V | The second bank of 16 palettes, copied to palette bank 13. |
| <a id="picture_bytes"></a>section 9 + 1024 | picture_bytes | `u24` | V | N, the byte count of the picture. |
| <a id="wide"></a>section 9 + 1027 | wide | `u8` | V | Non-zero: the picture is 128 halfwords (512 pixels) wide, else 64 halfwords (256 pixels); its height is N / 256 or N / 128 rows. |
| <a id="picture"></a>section 9 + 1028 | picture | `u8[N]` | V | 4-bit pixels, two per byte (the low nibble is the left pixel), copied into the video page at x = 384, y = 0. The file ends right after it in the stock files checked. |

## Behavior

- V (seen live 2026-12-05, the Potion's effect file served under another effect number and played by an ability): with every non-zero colour of both palette banks set to pure red, the effect's sparkles drew as solid red discs in the Enhanced view; with the palettes as they were and every picture byte set to 0x11, they drew as solid blocks of one colour. So an effect without its own HD texture is drawn from its file's palettes and picture.
- V: 16 effects (63, 65..74, 76..80: the summons) have their own HD texture (RefinedVFXTexture own_texture): their sprites on texture pages 6..8 take the HD sheet 1426 + 2 x effect (EffectNxd_SelectPageTexture, HdLayer_BuildTextures groups 15..17), whose palette colours are still read from the video page. The other 471 rows have own_texture 0.
- V: the effect heap starts at the texture section, so everything before it stays intact while the effect runs; the next load overwrites the buffer.

## Open questions

? whether the picture of an own-texture effect is shown at all (its sprites on pages 6..8 take the HD sheet).
