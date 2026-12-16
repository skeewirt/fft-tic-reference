# SoundBankPlaybackLayers

- **Kind:** observed behaviour
- **Scope:** every SEAD sound bank (.sab) the game plays
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SoundBankSab](../formats/SoundBankSab.md), [SoundCommandStreams](../formats/SoundCommandStreams.md), [SeadConfigFile](../formats/SeadConfigFile.md), [SoundCue_Play](../functions/SoundCue_Play.md), [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md), [MovieSound_LoadBank](../functions/MovieSound_LoadBank.md), [Sound_PlayNovelSe](../functions/Sound_PlayNovelSe.md), [Sound_CreateFromBank](../functions/Sound_CreateFromBank.md), [SoundBase_LoadSequences](../functions/SoundBase_LoadSequences.md), [SoundBase_AddSequence](../functions/SoundBase_AddSequence.md), [SoundBase_StartTrack](../functions/SoundBase_StartTrack.md), [SoundSequence_RunCommands](../functions/SoundSequence_RunCommands.md), [SoundTrack_RunCommands](../functions/SoundTrack_RunCommands.md), [SoundMacro_RunForSlot](../functions/SoundMacro_RunForSlot.md), [Sound_GetOutputBuses](../functions/Sound_GetOutputBuses.md), [SoundBank_ReadSoundPreset](../functions/SoundBank_ReadSoundPreset.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Playing a bank's sound walks a chain: Sound, Sequence, Track, Material. The Sound header says which takes play, in which category and on which bus; the Sequence says when each Track starts; the Track automates volume, pitch and panning; the Material is the HCA stream.

## Behavior

- V (code): 1. Sound_CreateFromBank builds the Sound object from the header's kind and calls its start function, which chooses the takes (behavior SoundTakeSelection).
- V (code): 2. The kind's loader turns each chosen SoundSequenceInfo entry into a running Sequence through SoundBase_AddSequence.
- V (code): 3. SoundSequence_RunCommands runs each Sequence's commands at every update. Command 2 starts a Track; the wait commands space the Tracks out.
- V (code): 4. SoundBase_StartTrack finds the Track's Material, and SoundTrack_RunCommands then runs the Track's own commands at every update (volume, pitch, panning).
- V (code): 5. Sound_GetOutputBuses gives the voice its buses: the Sound's own bus and its sends.
- V (code): a Track's bank number chooses the bank its Material comes from. When it equals the number of the Track's own bank (bank header +0x0A) the Material is in this bank; otherwise it is looked up in another loaded bank with that number (sub_1404FED20).
- V (code): a Track of class 2 (SoundTrack) plays another Sound instead of a Material: +4 is then that Sound's index (sub_14058F760). Every stock Track is class 1.
- V (code): a stop with a fade ends the running Tracks over the fade time. With Sound flag 0x80 of +0x19 the stop lets the active repeats finish instead. With flag 1 of +0x51 a stop without a fade time uses the header's own fade time (+0x58).
- V (code): up to four macros of the driver configuration can be attached to a Sound: at its start, at its stop, at every update and at its end (Sound header +0x0A, +0x0B, +0x52, +0x4F).
- V (data): in every stock bank read, a take plays at most one Track, with one exception: the second take of sound 616 of sound.sab plays Track 766 for 5.0 s and then Track 768 for 1.288 s.

## Notes

The game's own channels are a separate table: behavior GameSoundChannels. What each family of banks holds: behaviors MusicTrackIndex, VoiceBankIndex and MovieSoundBanks.

## Open questions

None recorded.
