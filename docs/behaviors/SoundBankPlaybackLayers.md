# SoundBankPlaybackLayers

- **Kind:** observed behaviour
- **Scope:** sound/common, sound/music and sound/movie SAB banks
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SoundBankSab](../formats/SoundBankSab.md), [SeadConfigFile](../formats/SeadConfigFile.md), [SoundCue_Play](../functions/SoundCue_Play.md), [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md), [MovieSound_LoadBank](../functions/MovieSound_LoadBank.md), [Sound_PlayNovelSe](../functions/Sound_PlayNovelSe.md), [SoundBase_LoadSequences](../functions/SoundBase_LoadSequences.md), [SoundBase_AddSequence](../functions/SoundBase_AddSequence.md), [SoundBase_StartTrack](../functions/SoundBase_StartTrack.md), [SoundBank_ReadSoundPreset](../functions/SoundBank_ReadSoundPreset.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A SAB bank is a layered graph: each sound names one or more sequences, each sequence carries a time window and a track command, each track names a material, and each material is one HCA stream. The game's own channels are a separate layer table in GameSoundManager.

## Behavior

- V (data, all five stock banks): bank header +10 is the bank type: 0 common (sound.sab), 1 novel, 4 event (sound_enhanced_event.sab), 5 UI (sound_enhanced_ui.sab), 10000 music (music_*.sab). Each Track header repeats the same value at +6.
- V (data): the snd chunk has one Sound header per bank sound id; common has 690 sounds, UI 124, event 17, music 1. A Sound header has version 0x18 (128 bytes), name offset +2, sequence-info count +5, sound id +8, a 128-byte header tail including duration float +36 (seconds, matching the sequence command's float and music material loop end / sample rate), and a variable sequence-info table at +u16[+26] (version > 5) or +u16[+2].
- V (data): every stock SoundSequenceInfo is 16 bytes (version 1): +4 u16 sequence index into the seq chunk, +6 u16 sequence key (copied to the Sequence header +4). The seq chunk has 906 common / 102 UI / 17 event / 1 music entries; the index is unique and sequential per bank.
- V (data): every Sequence header is version 4 at +0, +2 u16 0x20, +4 u16 key, +6 u16 0x20, +16 f32 window start seconds, +20 f32 window end seconds; the stock common bank has 12+ time-window variants (0..1, 1..10, 10..12, 7..12, 9..10, ...), the others use 0..0. At +32 sits a command stream: type 2 id 2 size 12 with u32 sequence ordinal, u16 flag (0/1), u16 track id, f32 duration, then a type 0 end marker; records are padded to 16 bytes (48-byte sequences have only the end marker).
- V (data): each Track header is 16 bytes: version 2, +4 u16 material index (ranges match mtrl count: common 0..809, UI 0..128, event 0..16, music 0), +6 u16 bank type, +8 u16 track id matching the Sequence command's u16 at payload +6, +10 u16 a second reference (equals the material index in common/event/UI, but 8/9 in the two music banks), +14 u16 0x10 = start of its command stream. Track records are 0x80 bytes in all stock banks; the stream uses the same 4-byte [type,4,id,size] command headers with 20-byte float payloads for types 1 and 2, then a type 0 end marker and padding; the five floats per command are not yet mapped to engine parameters.
- V (data): each Material header is 32 bytes: version 1, +4 u8 channels (2 stereo, 1 mono, 0 empty), +5 u8 codec (7 HCA, 0 empty), +6 u16 material id, +8 u16 sample rate (48000/44100/22050), +12 u32 loop start sample, +16 u32 loop end sample, +20 u32 bytes from +0x20 to the first HCA frame data (= 16 extra bytes + HCA header size), +24 u32 HCA frame data size (whole stream = HCA header size + this value), +28 u32 material number. Non-empty materials follow the 32-byte header with 16 extra bytes (at +0x20, u16 +2 = HCA header size) and the HCA stream at +0x30; empty materials are 32 bytes with codec 0.
- V (code): SoundBank_ReadSoundPreset (sub_1404FD7E0) calls the ISound virtual getters to copy a Sound header into the driver's preset block at SoundBase +256..+291 (name at +0, float +28 to +256, u32 +44 to +260, u32 +40 to +264, float +92 to +268, u32 +36 to +272, flags at +25 to +276/+277/+284/+286/+287, byte +33 to +278, u32 +72 to +280, byte +6 to +285, u16 +8 to +288, byte +81 bits to +290/+291).
- V (code): SoundBase_LoadSequences (sub_14053EC60) walks the SoundSequenceInfo table, resolves every sequence index through the seq chunk and passes each Sequence wrapper to SoundBase_AddSequence (sub_140504640), which allocates a runtime sequence slot and keeps the first sequence whose key equals the sound's +120 default (0xFFFF in the stock sounds). SoundBase_StartTrack (sub_14053AF10) resolves a Track wrapper from the trk chunk using the track index in the sequence data, builds a material track from it, and applies the track's float commands to the SoundBase.
- I: the 'layers' in the SAB data are therefore (bank -> sound -> sequence-info/sequence -> track -> material); the engine's five game channels are a separate concept documented in GameSoundChannels.

## Notes

Sequence/Track command payloads are recorded structurally; the effect of their type/id values on the mixer (volume, pitch, filter, envelope) is not decoded here.

## Open questions

? the meaning of the Track type 1/2 command ids and 5-float payloads; ? the exact roles of Sound header bytes +32/+34 and flags +25/+81; ? the meaning of the second track reference at +10 (8/9 in music banks); ? the exact selection rule that uses sequence window start/end and the one-byte selectors read by sub_1404FDAB0/sub_1404FD7A0 (both are 0 in every stock sequence).
