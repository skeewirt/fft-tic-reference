# SeadConfigMixer

- **Kind:** observed behaviour
- **Scope:** SEAD driver configuration (sead.config)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SeadConfigFile](../formats/SeadConfigFile.md), [SeadConfig_LoadCategories](../functions/SeadConfig_LoadCategories.md), [SeadConfig_LoadCategoryLayers](../functions/SeadConfig_LoadCategoryLayers.md), [SeadConfig_LoadBuses](../functions/SeadConfig_LoadBuses.md), [SeadCategory_LoadOne](../functions/SeadCategory_LoadOne.md), [SeadCategory_ApplyVolume](../functions/SeadCategory_ApplyVolume.md), [SoundCommand_ProcessQueue](../functions/SoundCommand_ProcessQueue.md), [SeadEvent_Switch](../functions/SeadEvent_Switch.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The SEAD mixer organises voices into seven hierarchical categories with voice limits, five named category layers plus two built-in layers, and ten routed buses with analysis sends. Pause, mode, jingle and user settings change category state through these layers instead of touching sounds directly.

## Behavior

- V (categories): config ctgr id 6 SubMaster (limit 75, root), 1 music (3, parent 6), 2 se (48, parent 6), 4 env (10, parent 2=se), 3 voice (6, parent 6), 5 UI (8, parent 6), 7 movie (3, root). The runtime loader stores id +192, parent +196, limit +200 (0 inherits an ancestor's limit; fallback 4) and depth +264; a category with no parent/root is depth 0/1 depending on the chain.
- V (category layers): the five config names are default(0), debug(1), mode(2), pause(3), jingle(4). SeadCategory_ApplyVolume (sub_14052D160) maps layer id >= 0 to category layer slot id+4, -2 ('SDebug') to slot 0 and -3 ('SUserConfig') to slot 1, then stores volume/fade into that 48-byte slot. SoundCommand_ProcessQueue command 3 resolves a requested layer name to its id (or the built-in names) and calls this apply function.
- V (buses): bus id 0 Master is the root output (route 0xFF) and has no effect; ids 1 BGM_Analysis, 2 SE_Analysis, 3 VOICE_Analysis are analysis sinks (route 0xFE, one effect each); id 4 SpeedChange_SE routes to Master, sends to SE_Analysis and has one effect; id 6 BGM routes to Master and sends to BGM_Analysis with no effect; id 7 VOICE_Reverb routes to Master, sends to VOICE_Analysis and has one effect; id 8 NormalSpeed_SE routes to Master and sends to SE_Analysis with no effect; id 5 SpeedChange_VOICE routes to VOICE_Reverb and has one effect; id 9 NormalSpeed_VOICE routes to VOICE_Reverb with no effect. Every bus starts at volume 1.0 and its active sends at 1.0.
- V (purpose): the SpeedChange/NormalSpeed bus pairs and the three analysis sends implement tempo/mode crossfades and per-bus analysis taps; categories route their voices into the bus graph while layers let the same category be muted/ducked independently for default, debug, mode, pause, jingle and user settings.
- V (game volume settings): GameSoundManager_SetVolumeSlider writes categories 0/1/(2+4)/3/5 on layer 'SUserConfig'; 0 is the master/default category id, 1 music, 2+4 se+env, 3 voice, 5 UI; the movie player gets slider 4 separately at +1504.
- V (events): SoundManager_Update calls SeadEvent_Switch with ids 2 and 4 when the game's fast-forward mode flips and id 0xB (11) when the jingle list becomes non-empty/empty; Movie_Start calls event 7 (pause_event), PauseManager_ApplyOn/Off call pause events; the evt chunk defines 16 event ids and names (Play1xSpeed..Play5xSpeed, ClassicMode, EnhancedMode, pause_event, pause_battle, pause_guide, init, pause_env_se, jingle_ducking, pause_controller_unconnect...).

## Notes

Category ids are the config ids, not array positions; the runtime category array has a default slot at index 0 before the config records. Effect bytes after each bus name are documented as present but their preset semantics are not decoded.

## Open questions

? the meaning of category +6/+10 and bus +11; ? whether the analysis buses are purely visualizer taps or also feed dynamics processing; ? the exact effect payload layout in bus/effect preset chunks.
