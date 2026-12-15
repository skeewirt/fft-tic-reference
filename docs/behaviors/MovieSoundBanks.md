# MovieSoundBanks

- **Kind:** observed behaviour
- **Scope:** sound/movie/*.sab and nxd.MovieData
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SoundBankSab](../formats/SoundBankSab.md), [Movie_Start](../functions/Movie_Start.md), [MovieSound_LoadBank](../functions/MovieSound_LoadBank.md), [MovieSubtitles_Step](../functions/MovieSubtitles_Step.md), [MovieSubtitles_ReadEntry](../functions/MovieSubtitles_ReadEntry.md), [PendingMovie_Select](../functions/PendingMovie_Select.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 86 movie sound files are 14 real folders (movie0000..movie0130) of six single-stream banks (bgm/voice/se x en/ja) plus two stray type-4005 test banks in movie0140; each real bank is one stereo 48 kHz HCA stream, type 5000 + folder/10, with Sound +32=1/2/3 for bgm/se/voice.

## Behavior

- V (data): 14 real folders movie0000..movie0130 have 6 files each: movieNNNN_bgm/_voice/_se in .en.sab and .ja.sab; bank type 5000..5013, flag 1, h8 0x0904, bank name movieNNNN, sound name movieNNNN_<stem>, +32=1 bgm/2 se/3 voice, +6=7, +34=1, +81=4, loop start/end 0; each folder's three stems share the same duration/size. Durations 48.134..290.401 s (folder 0000 68.118, 0010 48.134, 0020 93.034, 0030 229.001, 0040 127.967, 0050 172.267, 0060 89.201, 0070 111.334, 0080 88.067, 0090 131.534, 0100 130.534, 0110 218.601, 0120 290.401, 0130 96.801). movie0140 has test.en.sab/test.ja.sab, bank type 4005, sound vo_battlelinesbs001_001_001, not a movie bank.
- V (MovieData): 22 rows; rows 1..15 are Enhanced movies with sound_bank (+28) 0/20/30/10/40/50/30/-1/60/70/80/90/100/110/120 (rows 2 and 7 share 30, row 8 none); rows 16..22 are Classic with sound_bank -1 and a classic_path. Folder movie0130 is named by no row; Movie_Start loads slots 20/21/22 via MovieSound_LoadBank from sound/movie/movie%04d/movie%04d_{bgm,voice,se}.sab, each single-sound resource uses bank sound id 0.
- V (subtitles): nxd/text/movie has 9 English PZD files (274 lines) in ScionFiles/ScionLabels, mapping to UISubtitles-en sets: movie0020->20, movie0040->19, movie0060->1, movie0070->2, movie0080->3, movie0090->4, movie0100->5, movie0110->6, movie0120->7. Their voice paths sound/voice/movie/movieNNNN/... name no files; the audio is the continuous movieNNNN_voice.sab bank loaded on channel 21. UISubtitles.play_voice (+0x30) gates PanzerText_PlayLineVoice per subtitle line.
- V (files): 86 rows in data/audio/movie_banks.jsonl with folder/stem/language/type/duration/HCA fields.

## Notes

Full per-folder table is in docs/reference/audio.md; data/audio/movie_banks.jsonl has all 86 file rows.

## Open questions

? why movie0130 exists with no MovieData sound_bank 130; ? how the single voice stream's dialogue is synchronized to subtitle times (the per-line voice paths are absent).
