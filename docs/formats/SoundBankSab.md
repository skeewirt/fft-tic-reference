# SoundBankSab

- **Kind:** file format
- **Extension:** `.sab`
- **Area:** [Event system](../areas/event-system.md)
- **Read by:** [SoundCue_Play](../functions/SoundCue_Play.md), [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md), [MovieSound_LoadBank](../functions/MovieSound_LoadBank.md), [Sound_PlayNovelSe](../functions/Sound_PlayNovelSe.md), [GameSoundResource_Step](../functions/GameSoundResource_Step.md), [GameSoundResource_OpenBank](../functions/GameSoundResource_OpenBank.md), [GameSoundResource_StartCue](../functions/GameSoundResource_StartCue.md), [Sound_CreateFromBank](../functions/Sound_CreateFromBank.md), [SoundBank_HasSound](../functions/SoundBank_HasSound.md), [SoundBank_ReadSoundPreset](../functions/SoundBank_ReadSoundPreset.md), [SoundBase_LoadSequences](../functions/SoundBase_LoadSequences.md), [SoundBase_AddSequence](../functions/SoundBase_AddSequence.md), [SoundBase_StartTrack](../functions/SoundBase_StartTrack.md), [Sound_GetOutputBuses](../functions/Sound_GetOutputBuses.md), [GameSoundManager_InitBanks](../functions/GameSoundManager_InitBanks.md), [UnitVoiceEntry_Create](../functions/UnitVoiceEntry_Create.md), [BattleVoice_SetPattern](../functions/BattleVoice_SetPattern.md), [PanzerText_PlayLineVoice](../functions/PanzerText_PlayLineVoice.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

SEAD sound bank (tag sabf, version 2): every sound effect, music track, voice line and movie soundtrack of the game. Four tables, Sounds, Sequences, Tracks and Materials, with one CRI HCA stream in each Material.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>+0x00 | magic | `char[4]` | V | sabf |
| <a id="version"></a>+0x04 | version | `u8` | V | 2. |
| <a id="single_sound"></a>+0x05 | single_sound | `u8` | V | Data: 0 in the common and multi-cue voice banks, 1 in the banks that hold one sound (music, single voice lines, movies). Bit 0 is read by SoundBank_HasSound: with it set, entry 0 is looked at whatever number was asked for. A bank with the bit set and an empty entry 0 closes the game (seen live 2027-01-01: a read past the file at 0x1404F6B77). |
| <a id="header_size"></a>+0x06 | header_size | `u16` | V | 0x10. |
| <a id="chunk_count"></a>+0x08 | chunk_count | `u8` | V | 4. |
| <a id="name_length"></a>+0x09 | name_length | `u8` | V | Length of the bank name without its final zero. The chunk table starts at 0x10 + ((length + 16) & 0xF0). |
| <a id="bank_number"></a>+0x0A | bank_number | `u16` | V | The number Tracks use to name a bank (see Track +6): 0 sound, 1 novel, 4 enhanced_event, 5 enhanced_ui, 10000 every music bank, 5000..5013 movies, and a number or range for each voice family (behavior VoiceBankIndex). |
| <a id="file_size"></a>+0x0C | file_size | `u32` | V | In bytes. |
| <a id="bank_name"></a>+0x10 | bank_name | `char[]` | V | Zero-terminated, padded to 16 bytes. |
| <a id="chunk_table"></a>after the name | chunk_table | `struct[16] x 4` | V | Tag char[4] ('snd ', 'seq ', 'trk ', 'mtrl', in this order), u16 version 0, u16 header size 0x10, u32 chunk offset from the file start, u32 0. |
| <a id="chunk header"></a>chunk + 0x00 | chunk header | `struct[16]` | V | +2 u16 offset of the offset table (0x10); +4 entry count; then one u32 offset per entry, from the chunk start. 0xFFFFFFFF marks an empty slot: only the sound tables of the multi-cue voice banks have them. Entries begin at the next multiple of 16. |
| <a id="sound: version"></a>sound + 0x00 | sound: version | `u8` | V | 0x18 in every stock Sound (a 128-byte header). |
| <a id="sound: last choice"></a>sound + 0x01 | sound: last choice | `u8` | V | 0xFF in the file. In memory the kinds 2, 3 and 4 keep their last choice or position here. |
| <a id="sound: name offset"></a>sound + 0x02 | sound: name offset | `u16` | V | From the start of the Sound. |
| <a id="sound: kind"></a>sound + 0x04 | sound: kind | `u8` | V | 1 Sound, 2 RandomSound, 3 OrderSound, 4 CycleSound, 5 SwitchSound: which takes play (behavior SoundTakeSelection). |
| <a id="sound: take count"></a>sound + 0x05 | sound: take count | `u8` | V | Number of SoundSequenceInfo entries. |
| <a id="sound: category"></a>sound + 0x06 | sound: category | `u8` | V | Category id of the driver configuration: 1 music, 2 se, 3 voice, 4 env, 5 UI, 7 movie. It sets the volume setting that applies and the limit of sounds at once. |
| <a id="sound: priority"></a>sound + 0x07 | sound: priority | `u8` | V | When the category is full, the new sound replaces the playing one with the lowest priority, or is refused when its own is lower than that. 128 in every stock Sound. |
| <a id="sound: id"></a>sound + 0x08 | sound: id | `u16` | V | The slot number in the multi-sound banks, the file number in music banks, the line number in single voice lines, 0/1/2 in movie banks. The game asks by slot; a request with bit 0x40000000 asks by this id. |
| <a id="sound: macro at start"></a>sound + 0x0A | sound: macro at start | `u8` | V | Number of a macro of the driver configuration, run when the sound starts. 0: none. |
| <a id="sound: macro at stop"></a>sound + 0x0B | sound: macro at stop | `u8` | V | Run when the sound is stopped. 0: none (every stock Sound). |
| <a id="sound: volume"></a>sound + 0x0C | sound: volume | `f32` | V | Base volume, multiplied with every other volume. 0.8 for most common sounds, 0.5 to 0.72 for most music, 1.0 for movies. |
| <a id="sound: cycle time min, max"></a>sound + 0x10 | sound: cycle time min, max | `u32 x 2` | V | Milliseconds; kind 4 only. 0 in stock. |
| <a id="sound: cycle group limit"></a>sound + 0x18 | sound: cycle group limit | `u8` | V | Kind 4 only: the most weighted groups that play at once. 0 in stock. |
| <a id="sound: flags"></a>sound + 0x19 | sound: flags | `u8` | V | 1 or 8: ignore requests to change the pan angle; 4: set on exactly the stock sounds whose stream has a loop (copied to the start preset; looping itself does not need it); 8: play on the centre speaker; 0x20: kind 2 may repeat its last take; 0x80: a stop lets the active repeats finish. Bits 2, 0x10 and 0x40 are read too; their effect is not known. |
| <a id="sound: take table offset"></a>sound + 0x1A | sound: take table offset | `u16` | V | Offset of the SoundSequenceInfo table, from the start of the Sound. |
| <a id="sound: preset float"></a>sound + 0x1C | sound: preset float | `f32` | ? | 30.0 in every stock Sound; copied to the start preset. |
| <a id="sound: bus"></a>sound + 0x20 | sound: bus | `u8` | V | Output bus id of the driver configuration: 4 SpeedChange_SE (common sounds, jingles), 5 SpeedChange_VOICE (voices), 6 BGM (music), 1/2/3 the analysis buses (movie bgm/se/voice), 8 NormalSpeed_SE (two UI sounds), 9 NormalSpeed_VOICE (four voice sounds). An id with no bus falls back to bus 0. |
| <a id="sound: output mask"></a>sound + 0x22 | sound: output mask | `u8` | V | Which outputs the sound plays on, as bits: 1 its bus and sends, 2 and 8 two outputs the driver creates itself. 1 in every stock Sound. |
| <a id="sound: name length"></a>sound + 0x23 | sound: name length | `u8` | V | Length of the Sound's name without its final zero. |
| <a id="sound: duration"></a>sound + 0x24 | sound: duration | `f32` | V | Seconds: the longest take. |
| <a id="sound: send bus ids"></a>sound + 0x30 | sound: send bus ids | `u8[4]` | V | Extra buses the sound is also sent to. |
| <a id="sound: send volumes"></a>sound + 0x34 | sound: send volumes | `f32[4]` | V | One per send. |
| <a id="sound: send count"></a>sound + 0x44 | sound: send count | `u8` | V | 0 in every stock Sound. |
| <a id="sound: effect count"></a>sound + 0x45 | sound: effect count | `u8` | V | 0 in every stock Sound. |
| <a id="sound: effect table offset"></a>sound + 0x46 | sound: effect table offset | `u16` | V | Offset of the list of effect records, from the start of the Sound. |
| <a id="sound: parameter table offset"></a>sound + 0x4C | sound: parameter table offset | `u16` | V | Offset of the named parameter records (32 bytes each). |
| <a id="sound: parameter count"></a>sound + 0x4E | sound: parameter count | `u8` | V | 0 in every stock Sound. |
| <a id="sound: macro at end"></a>sound + 0x4F | sound: macro at end | `u8` | V | Run when the sound has ended. 0: none. |
| <a id="sound: flags 2"></a>sound + 0x51 | sound: flags 2 | `u8` | V | 1: a stop without a fade time uses +0x58; 8: the second spread formula of the panning; 0x10: random volume (+0x68, +0x6C); 0x20: random pitch (+0x70, +0x74). Bits 2 and 4 are read too; their effect is not known. Stock: 4 or 5. |
| <a id="sound: macro at update"></a>sound + 0x52 | sound: macro at update | `u8` | V | Run at every update while the sound plays. 0: none (every stock Sound). |
| <a id="sound: stop fade time"></a>sound + 0x58 | sound: stop fade time | `f32` | V | Seconds, used with flag 1 of +0x51. |
| <a id="sound: preset float 2"></a>sound + 0x5C | sound: preset float 2 | `f32` | ? | 1.0 in every stock Sound; copied to the start preset. |
| <a id="sound: beat data offset"></a>sound + 0x60 | sound: beat data offset | `u16` | V | 0 in every stock Sound. |
| <a id="sound: marker data offset"></a>sound + 0x62 | sound: marker data offset | `u16` | V | 0 in every stock Sound. |
| <a id="sound: pitch"></a>sound + 0x64 | sound: pitch | `f32` | V | Base playback rate, multiplied with every other pitch. 1.0 in every stock Sound. |
| <a id="sound: random volume max, min"></a>sound + 0x68 | sound: random volume max, min | `f32 x 2` | V | A factor drawn once at the start, when flag 0x10 of +0x51 is set (never in stock). |
| <a id="sound: random pitch max, min"></a>sound + 0x70 | sound: random pitch max, min | `f32 x 2` | V | A factor drawn once at the start, when flag 0x20 of +0x51 is set (never in stock). |
| <a id="sound: default sequence key"></a>sound + 0x78 | sound: default sequence key | `u16` | V | 0xFFFF in every stock Sound, which no stock Sequence has. |
| <a id="sound: sample rate"></a>sound + 0x7C | sound: sample rate | `u32` | V | 48000 in every stock Sound, also where the stream itself is 44100 or 22050. |
| <a id="sound: selector name"></a>after the sound's name | sound: selector name | `struct + char[]` | V | Kind 5 only, at name offset + ((name length + 16) & 0xF0): +0 u8 1, +1 u8 length, +2 u16 0x10, and the name at +0x10. The driver parameter whose value chooses the take (behavior SoundTakeSelection). |
| <a id="soundsequenceinfo"></a>take | SoundSequenceInfo | `struct[16] x take count` | V | +0 u8 version 1, +2 u16 size 0x10, +4 u16 sequence index, +6 u16 sequence key (same as Sequence +4), the rest zero. |
| <a id="sequence: header"></a>sequence + 0x00 | sequence: header | `struct[32]` | V | +0 u8 version 4, +2 u16 size 0x20, +4 u16 key, +6 u16 offset of the commands 0x20, +8..15 zero. |
| <a id="sequence: weight, group"></a>sequence + 0x10 | sequence: weight, group | `u8, u8` | V | Sounds of kinds 2, 3 and 4: the take's weight and group. |
| <a id="sequence: window"></a>sequence + 0x10 (kind 5) | sequence: window | `f32 x 2` | V | Sounds of kind 5: start and end of the selector values this take plays for. The same bytes as weight and group. |
| <a id="sequence: commands"></a>sequence + 0x20 | sequence: commands | `commands` | V | See format SoundCommandStreams. Padded to 16 bytes. |
| <a id="track: version"></a>track + 0x00 | track: version | `u8` | V | 2. |
| <a id="track: class"></a>track + 0x01 | track: class | `u8` | V | 1 MaterialTrack (every stock Track), 2 SoundTrack. |
| <a id="track: material index"></a>track + 0x04 | track: material index | `u16` | V | For class 2 the index of the Sound to play. |
| <a id="track: bank number"></a>track + 0x06 | track: bank number | `u16` | V | The bank the Material comes from; the bank's own number in every stock Track. |
| <a id="track: id"></a>track + 0x08 | track: id | `u16` | V | The id the Sequence's track command names. |
| <a id="track: material number"></a>track + 0x0A | track: material number | `u16` | V | Data: equal to the Material's +0x1C in every stock Track. No reader was found: the Material is found by +4. |
| <a id="track: command offset"></a>track + 0x0E | track: command offset | `u16` | V | 0x10. See format SoundCommandStreams. |
| <a id="material: version"></a>material + 0x00 | material: version | `u8` | V | 1. |
| <a id="material: header size"></a>material + 0x02 | material: header size | `u16` | V | 0x20. |
| <a id="material: channels"></a>material + 0x04 | material: channels | `u8` | V | 2 stereo, 1 mono, 0 empty. |
| <a id="material: codec"></a>material + 0x05 | material: codec | `u8` | V | 7 HCA (every stock stream), 1 PCM (signed 16-bit, interleaved), 2 ADPCM (the Microsoft form), 0 empty. An empty Material is the 32-byte header alone. |
| <a id="material: id"></a>material + 0x06 | material: id | `u16` | V | The material index; 0 when empty. |
| <a id="material: sample rate"></a>material + 0x08 | material: sample rate | `u16` | V | 48000, 44100 or 22050. |
| <a id="material: loop start, end"></a>material + 0x0C | material: loop start, end | `u32 x 2` | V | First and last sample of the loop, 0 without one. For an HCA stream, with D the encoder delay and P the padding of the HCA header: start = start block x 1024 - D + 128; end = (end block + 1) x 1024 - D - P - 1. |
| <a id="material: audio data offset"></a>material + 0x14 | material: audio data offset | `u32` | V | From +0x20 to the first audio byte. HCA: 16 plus the HCA header size. PCM: 0 when the samples follow the header. |
| <a id="material: audio data size"></a>material + 0x18 | material: audio data size | `u32` | V | Bytes of samples or frames, without the HCA header. |
| <a id="material: number"></a>material + 0x1C | material: number | `u32` | V | Data: the material index in the multi-sound banks, the line number in single voice lines, a number of its own in music banks. |
| <a id="material: hca info"></a>material + 0x20 | material: HCA info | `struct[16]` | V | Codec 7: +0 u8 1, +1 u8 its size 16, +2 u16 HCA header size, +4 u16 HCA frame size, +6 u16 loop start block, +8 u16 loop end block, +10 u16 encoder delay, +12 u8 1: decoded by the HCA mixer, +13 u8 1: the frames are scrambled (each byte combined by XOR with a 256-byte table, starting at the frame's offset plus the material number). The last two are 0 in every stock bank read. |
| <a id="material: hca stream"></a>material + 0x30 | material: HCA stream | `HCA` | V | Codec 7: a whole CRI HCA file, version 2.0, not encrypted in any stock bank read. |

## Behavior

- V (code): how the four tables work together when a sound plays: behavior SoundBankPlaybackLayers.
- V (data): the common banks are sound.sab (690 sounds), sound_enhanced_ui.sab (124), novel.sab (80) and sound_enhanced_event.sab (17).
- V (data): the other families are 100 music banks, 86 movie banks and 14,355 voice banks; 171 of the voice banks (304 files with both languages) hold many cues, every other one holds a single sound.
- V (data): a Material can be shared: in sound.sab 98 Tracks use Material 683, in novel.sab 44 use Material 80. No Sequence and no Track id is shared inside a bank.
- V (data): 26 Sequences of sound.sab hold only the end command: such a take plays nothing.
- V (code, seen live 2026-12-15): the driver plays a PCM stream as well as an HCA one. An effect in mono at 44100 Hz played once and ended; a song in PCM looped, its next pass asked for every 3.000 s, the length of its loop. A loop needs only the Material's loop points: a Track always starts its voice with looping allowed (sub_14058F020).
- V (code): an ADPCM stream has its own info at +0x20: +4 u16 block size, +8 u32 and +12 u32 first and last sample of the loop; a block holds 2 x size / channels - 12 samples.

## Referenced by

- Observed behaviours: [MovieSoundBanks](../behaviors/MovieSoundBanks.md), [MusicTrackIndex](../behaviors/MusicTrackIndex.md), [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md), [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

Checked entry by entry over the common, music, movie, multi-cue, unit and facility voice banks (4,006 files).

## Open questions

? Sound +0x1C (30.0 in stock) and +0x5C (1.0 in stock); ? Sound flags +0x19 bits 2, 0x10, 0x40 and +0x51 bits 2, 4.
