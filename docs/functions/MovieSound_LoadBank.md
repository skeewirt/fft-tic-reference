# MovieSound_LoadBank

- **Address:** `0x1401D7608`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MovieSound_LoadBank(void *sound, int slot, int number)`
- **Callers:** Movie_Start
- **Callees:** GameSoundResource_Release, Str_Format, Mem_Alloc, GameSoundResource_Construct, sub_1401D7760

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads one sound bank of a movie.

## Behavior

- V: returns at once when the number is negative.
- V: slot 20 / 21 / 22 formats 'sound/movie/movie%04d/movie%04d_bgm.sab' / '_voice.sab' / '_se.sab' with the number and loads that bank.
- V: the formatted path is passed to GameSoundResource_Construct in rdx with r8d = slot and r9d = 0; sub_1401D5EB0 stores the channel and id, opens the movie .sab bank with Resource_FindOrOpen and runs GameSoundResource_Step.
- V: the resource slot is the 5 x 23 channel table: slot 20 is stored at obj+1008 (layer 3, channel 20), slot 21 at obj+1200 and slot 22 at obj+1208 (layer 4, channels 21 and 22). sub_1401D7760 first clears all five layers of that channel.
- V: Movie_Start loads slots 20, 21 and 22 from the MovieData row's sound_bank field (+28) in that order; sub_140116598 stops channels 20..22.
- V: the 14 real movie folders movie0000..movie0130 each hold six files: movieNNNN_bgm, _voice and _se in en and ja (bank numbers 5000..5013, one 48 kHz stereo stream each). movie0140 has only two stray test banks, with the bank number of battle voice lines (4005).

## State touched

- Calls: [GameSoundResource_Release](GameSoundResource_Release.md), [Str_Format](Str_Format.md), [Mem_Alloc](Mem_Alloc.md), [GameSoundResource_Construct](GameSoundResource_Construct.md)

## Referenced by

- Appears in flows: [MovieStart](../flows/MovieStart.md)
- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md), [MovieSoundBanks](../behaviors/MovieSoundBanks.md), [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Name is ours.

## Open questions

None recorded.
