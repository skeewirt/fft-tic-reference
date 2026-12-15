# MusicTrackIndex

- **Kind:** observed behaviour
- **Scope:** sound/music/*.sab and the music tables
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SoundBankSab](../formats/SoundBankSab.md), [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md), [sub_1401D9174](../functions/sub_1401D9174.md), [sub_1402BAB78](../functions/sub_1402BAB78.md), [Scene_StartMusic](../functions/Scene_StartMusic.md), [Music_StartSceneTracks](../functions/Music_StartSceneTracks.md), [EventSlot_LoadTrack](../functions/EventSlot_LoadTrack.md), [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md), [JingleMap_Build](../functions/JingleMap_Build.md), [Jingle_Play](../functions/Jingle_Play.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every one of the 100 music banks maps a file index 0..99 to music id 1..100 (SoundEnhanced rows 150..249, resource 10..109), BGM mode rows/titles, BGMTransition and Jingle rows, and ScenarioSetup scene usage; 64 tracks are used by scenes, 3 have no BGM mode row and 2 are unused.

## Behavior

- V (data): all 100 banks sound/music/music_%05d.sab have bank type 10000, flag 1, h8 0x0504, bank name 'music', one sound/sequence/track/material, stereo 48 kHz HCA frame data; Sound +32=6, +6=1 on 90 files and 2 on 10, +25=4 on 85, +8=file index, name FID_MUSIC_TRACK_%03u_OGG (index+1); durations 2.403..338.241 s; 85 have loop_end > 0 (83 loop_start non-zero); 15 have loop_end=0.
- V (mapping): SoundEnhanced rows 150..249 are one-to-one with indices 0..99: resource = 10+index (path sound/music/music_%05d.sab), cue=0, Unknown10 (track/music id) = index+1 = 1..100. Rows 251/253 reuse resource 41 (music_00031.sab) and row 252 resource 109 (music_00099.sab), all with track 0 and no BGM/jingle/transition reference.
- V (BGM mode): nxd.BGMMode-en has 97 rows: tab 0 rows 0..86 (87 tracks) and tab 1 rows 87..96 (10 jingles). Indices 97 (music id 98), 98 (99) and 99 (100) have no BGM mode row; 97 has 2 scene uses, 98 and 99 are unused by BGM mode, transition, jingle and ScenarioSetup.
- V (transitions/jingles): BGMTransition has 14 rows (0/10 have SoundEnhanced 0); the other 12 reference track indices 25/31/40/40/40/51/52/53/54/55/40/89. Jingle has rows 1..10 referencing track indices 19/20/44/21/23/48/46/47/22/45 (music ids 20/21/45/22/24/49/47/48/23/46), exactly the tab-1 tracks. JingleMap_Build inserts SoundEnhanced.track -> Jingle id so EventMusic_LoadTrack (key track+1) calls Jingle_Play.
- V (scene use): ScenarioSetup has 887 rows (713 nonzero event ids 1..743; 174 zero rows). Column music is a 1-based music id in 665 rows and music_2 in 221 rows; 64 distinct tracks appear (60 in slot 1, 25 in slot 2). ScenarioSetup_ApplyRecord writes the bytes to scene words 0x140D407C4/C8 sign-extended; Scene_StartMusic -> Music_StartSceneTracks -> EventSlot_LoadTrack passes the id as the track; sub_1402BAB78 passes pending id-1 to EventMusic_LoadTrack on channel 8; sub_1401D9174 binds a transition's SoundEnhanced track field as a music id to slot 1.
- V: event opcode 0x84 at 0x14023D6D0 calls EventMusic_LoadTrack(sound manager, 9, operand_byte + 44); the only stock use is event093.e operand 2 -> track 46 = music_00046.sab (music id 47, BGM mode row 93 'Good Times S', Jingle 7).
- V (data): music_00069 has track/sequence id 100 instead of 69; Track +10 (second reference) is index+8 on 88 tracks, 0..7 on indices 92..99, 101/102/103 on 4/18/59 and 100 on 69 (role open). Index rows and per-track usage lists are in data/audio/music_tracks.jsonl.

## Notes

The full 100-row table is in docs/reference/audio.md and data/audio/music_tracks.jsonl. BGM mode titles are localized in nxd.BGMMode-<lang>.

## Open questions

? whether the 15 non-looping tracks are meant to be one-shot cues; ? what the extra SoundEnhanced rows 251..253 are for; ? the exact role of Track +10.
