# GameSoundChannels

- **Kind:** observed behaviour
- **Scope:** ffto::Game::Sound::GameSoundManager (global g_SoundManager)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [GameSoundManager_Construct](../functions/GameSoundManager_Construct.md), [GameSoundManager_ClearChannel](../functions/GameSoundManager_ClearChannel.md), [GameSoundManager_IsChannelBusy](../functions/GameSoundManager_IsChannelBusy.md), [sub_1401D80A8](../functions/sub_1401D80A8.md), [GameSoundManager_StopCue](../functions/GameSoundManager_StopCue.md), [GameSoundManager_FadeChannel](../functions/GameSoundManager_FadeChannel.md), [GameSoundManager_SetVolumeSlider](../functions/GameSoundManager_SetVolumeSlider.md), [SoundCue_Play](../functions/SoundCue_Play.md), [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md), [MovieSound_LoadBank](../functions/MovieSound_LoadBank.md), [Sound_PlayNovelSe](../functions/Sound_PlayNovelSe.md), [GameSoundResource_StartCue](../functions/GameSoundResource_StartCue.md), [GameSoundManager_IsCuePlaying](../functions/GameSoundManager_IsCuePlaying.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The game sound manager owns a 5-layer by 23-channel table of sound resources. Each logical channel holds at most one resource per layer; the layers let cues, event music, novel effects and movie banks reuse the same channel numbers without clobbering each other.

## Behavior

- V (object layout, GameSoundManager_Construct 0x1401D61B0): +156 is a 23-dword array of the last sound id set on each channel; +252 is a 5-dword user-volume slider array; +296 starts 5 x 23 = 115 resource pointers (5 layers of 23 qwords, layer k at +296+184*k, channel c at +8*c); +1216..+1255 is a 5-qword bank-handle row (sound.sab at +1216, novel.sab at +1232), +1256 is the sound_enhanced_ui.sab handle, +1264/+1288 are the unit-voice and facility-voice manager lists, +1328 is the transition queue, +1384 is the jingle/event-sound player and +1424..+1496 its hash records/list.
- V: layer 0 (+296) holds ordinary game resources built by GameSoundResource_StartCue (sub_1401D736C): path sound/common/sound.sab, channel c, sound id = remapped cue id. sub_1401D80A8 stores a3-1 in +156+4*c and creates that resource; GameSoundManager_StopCue (sub_1401D80EC) clears the same slot when the ids match.
- V: layer 1 (+480) holds event music resources built by EventMusic_LoadTrack: channel 8 is the scene BGM track (sub_1402BAB78 passes track-1 after the 1-based pending value), channel 9 is the event-script track (event opcode 0x84); each resource path is sound/music/music_%05u.sab formatted with the track number, channel and bank sound id 0. The hash map at player+8 maps track numbers that are jingles to Jingle_Play instead of loading a music bank.
- V: layer 2 (+664) holds novel SE resources built by Sound_PlayNovelSe: path sound/common/novel.sab, sound id = the function argument, channel chosen from 13..19; the novel.sab bank handle at manager+1232 is loaded by NovelReader_Open and released while clearing the whole +664 row by sub_1401DFE00.
- V: layer 3 (+848) holds movie BGM (MovieSound_LoadBank slot 20 -> resource at +1008 = layer 3 channel 20), from sound/movie/movie%04d/movie%04d_bgm.sab.
- V: layer 4 (+1032) holds movie voice and movie SE (MovieSound_LoadBank slot 21 -> +1200 = layer 4 channel 21, slot 22 -> +1208 = layer 4 channel 22), from movie%04d_voice.sab and movie%04d_se.sab.
- V (logical channels): ch 8 = scene BGM; ch 9 = event BGM; ch 10 = single-shot UI/menu/battle cue (PlayCue called from 76 functions, Stop at sub_1402BAB04, also stopped by EventControl_PausedTick when its id is 65); ch 12 = event UI/message dispatch cue (EventCmd_UiDispatch and sub_14020CC50, stopped by sub_1402BA96C); ch 13..19 = seven effect-cue channels (SoundCue_Play, remapped ids kept in dword_14375F8C4[0..6], cleared by sub_140346600) on layer 0 and the seven novel-SE channels on layer 2; ch 20..22 = movie bank channels.
- V (multiplexing rules): GameSoundManager_IsChannelBusy (sub_1401D7808) walks the five layer slots for a channel and returns 1 if any holds a resource in loading/playing state, so SoundCue_Play, Sound_PlayNovelSe and the music loader all see a channel busy across every layer. ClearChannel (sub_1401D7760) marks every non-null layer resource of the channel with state 4 (stops it) and, for channel 8 only, resets the jingle player list; FadeChannel (sub_1401D6F2C) writes volume/fade to every active layer resource of the channel and calls sub_1401D6080 to apply them to the SEAD runtime voices.
- V: GameSoundManager_InitBanks (sub_1401D6600) loads sound/common/sound.sab into manager+1216 and sound/common/sound_enhanced_ui.sab into manager+1256, sets EventSound/BattleSound state parameters, and stores the sound manager as the owner of the player at +1384. Many short cues play on channel 10 through PlayCue with bank sound ids 0..0x84 (e.g. 1,2,3,5,0x12,0x43,0x71,0x76,0x85 as a3 = id+1).
- V: GameSoundManager_SetVolumeSlider (sub_1401D6E48) maps slider index 0..4 to categories 0, 1, 2+4, 3, 5 and calls sub_14009B2E8(category, value, layer 'SUserConfig'); slider 4 also copies to the movie player volume. The sliders live on the GameSoundManager +252..+268 words.

## Notes

The five layers are not the same thing as the five category layers in SeadConfigFile: GameSoundManager layers are banks of sound resources; sead.config category layers are volume/mute states per category.

## Open questions

? why movie BGM uses layer 3 channel 20 while movie voice/SE use layer 4 channels 21/22; ? the meaning of sound id 65 and the other non-UI PlayCue ids; ? what game_sound manager +1424..+1496 hash records hold in full.
