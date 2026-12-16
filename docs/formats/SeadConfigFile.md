# SeadConfigFile

- **Kind:** file format
- **Extension:** `.config`
- **Area:** [Event system](../areas/event-system.md)
- **Read by:** [SoundMacro_RunForSlot](../functions/SoundMacro_RunForSlot.md), [SeadConfig_LoadCategories](../functions/SeadConfig_LoadCategories.md), [SeadConfig_LoadCategoryLayers](../functions/SeadConfig_LoadCategoryLayers.md), [SeadConfig_LoadBuses](../functions/SeadConfig_LoadBuses.md), [SeadCategory_LoadOne](../functions/SeadCategory_LoadOne.md), [SeadCategory_ApplyVolume](../functions/SeadCategory_ApplyVolume.md), [SoundCommand_ProcessQueue](../functions/SoundCommand_ProcessQueue.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Driver configuration for the SEAD sound engine (sound/driverconfig/sead.config, 8,912 bytes): a 'scnf' container with 13 chunks for the category tree, mixer buses, category layers, events, effect presets, curves and platform settings.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>0x00 | magic | `char[4]` | V | 'scnf'. |
| <a id="version/pad"></a>0x04 | version/pad | `u16` | V | 0 in the stock file. |
| <a id="chunk_table_offset"></a>0x06 | chunk_table_offset | `u16` | V | 0x10. |
| <a id="chunk_count"></a>0x08 | chunk_count | `u32` | V | 13 in the stock file. |
| <a id="file_size"></a>0x0C | file_size | `u32` | V | 8,912 (0x22D0), matching the file length. |
| <a id="chunk_table"></a>0x10 | chunk_table | `struct[16] x chunk_count` | V | Tag char[4], u16 version (0), u16 header size (0x10), u32 offset from file start, u32 0. Tags in the stock order: ctgr, bus , mcr , epsp, eps , curv, expr, hcam, evt , ctgl, spka, pext, zeon. |
| <a id="chunk_header"></a>chunk + 0x00 | chunk_header | `struct[16]` | V | +0 u8 layout selector (1 for ctgr/epsp/zeon, 3 for bus , 0 for the rest), +1 u8 0, +2 u16 header size (0x10 except spka 0x50), +4 u32 count/sample-rate, +8..15 zero; the u32 offset table follows at +0x10 and its offsets are relative to the chunk start (aligned entries, usually 16 bytes). hcam is a single 16-byte header with u32 +4 = 44100, not a table; spka is an 80-byte block of speaker-angle floats. |
| <a id="ctgr offset table"></a>ctgr + 0x10 | ctgr offset table | `u32[7]` | V | Seven 0x20-byte category records. In the stock file: SubMaster(id 6, limit 75, parent 0), music(1, 3, 6), se(2, 48, 6), env(4, 10, 2), voice(3, 6, 6), UI(5, 8, 6), movie(7, 3, 0). |
| <a id="category header"></a>category + 0x00 | category header | `struct[16]` | V | +0 u8 version 3, +1 u8 category id (1 music, 2 se, 3 voice, 4 env, 5 UI, 6 SubMaster, 7 movie), +2 u16 0x10, +4 i16 voice/instance limit (non-negative, 0 inherits parent; I), +6 u16 unused by the loader in the stock file (9,5,2,3,5,2,5), +8 i16 parent category id (0 root), +10 u16 same as +8 in the stock file, +12..15 zero; +16 name char[16] NUL-padded. |
| <a id="bus offset table"></a>bus + 0x10 | bus offset table | `u32[10]` | V | Ten bus records in stock id order: Master(0), BGM_Analysis(1), SE_Analysis(2), VOICE_Analysis(3), SpeedChange_SE(4), SpeedChange_VOICE(5), BGM(6), VOICE_Reverb(7), NormalSpeed_SE(8), NormalSpeed_VOICE(9). Each record is 0x30 header + 0x10 name + effect_count x 0x20 effect data. |
| <a id="bus header"></a>bus record + 0x00 | bus header | `struct[48]` | V | +0 u8 version 3, +1 u8 bus id, +2 u16 0x30, +4 i8 output route (0xFF Master/root, 0xFE analysis sink, otherwise destination bus id), +5 u8 effect count, +6 u8[4] send bus ids, +10 u8 send count, +11 u8 flags/unknown (0x06,0x0C,0x0B,0x0E,0x03,0x11 values in stock), +12 f32 bus volume (1.0), +16 f32[4] send volumes (1.0 for active sends), +32..47 zero. |
| <a id="bus name and effects"></a>bus + 0x30 | bus name and effects | `char[16] + effect[]` | V | The bus name at +0x30. With effect count 1, 32 bytes follow at +0x40 (stock: each analysis bus, SpeedChange_SE, VOICE_Reverb and SpeedChange_VOICE); effect bytes: 16-byte parameter block then a 16-byte effect descriptor (02 09 10 00 ...); the effect parameter meaning is not decoded. |
| <a id="ctgl category layers"></a>ctgl + 0x10 | ctgl category layers | `offset table + 0x20 records` | V | Five 0x20-byte layer records: default(id 0), debug(1), mode(2), pause(3), jingle(4). Header: +0 u8 0, +1 u8 layer id, +2 u16 0x10, +4 u16 (7,5,4,5,6 in stock; not copied by the runtime loader), +6..15 zero; +16 name char[16]. |
| <a id="evt events"></a>evt + 0x10 | evt events | `offset table + variable records` | V | Sixteen event records id 0..15: names Play1xSpeed..Play5xSpeed, ClassicMode, EnhancedMode, pause_event, pause_battle, pause_guide, init, pause_env_se, jingle_ducking, pause_controller_unconnect, pause_controller_unconnect_ON, pause_controller_unconnect_OFF. Each starts +0 u8 version 2, +1 u8 id, +2 u16 0x10, +4 u16 length/data value, +16 name; the remaining payload holds on/off sub-event blocks used by the sound engine's event switch. |
| <a id="mcr/epsp/eps/curv/expr/hcam/spka/pext/zeon"></a>other chunks | mcr/epsp/eps/curv/expr/hcam/spka/pext/zeon | `chunks` | V | mcr: 6 macros, each a list of commands with 4-byte headers (type, 4, id, payload size); macro 0 is empty, and a Sound names a macro by its number (format SoundBankSab); epsp/eps: 6 effect preset packs and 22 effect descriptors; curv: 1 curve; expr: 2 external parameters; hcam: header u32 44100; spka: 80 bytes of speaker-angle floats; pext: empty platform-extra list; zeon: empty zero-one list. Their record layouts were not decoded in this pass. |

## Behavior

- V (loader sub_1404F9E50, SeadConfig_LoadCategories): reads ctgr into 268-byte entries with dword +0 = category id, name at +4, dword +260 = parent id (config +8 signed), word +264 = depth computed by walking the parent chain until the root id.
- V (loader sub_14052C570, SeadCategory_LoadOne): copies config +1 to runtime +192, +8 to +196, the non-negative +4 to +200 and +4 again into the category layer array capacity; when +4 is 0/negative it walks parents for a non-zero limit, and if none is found uses 4. The runtime category also creates a 48-byte DynamicValue array for the layer settings.
- V (loader sub_1404FA270, SeadConfig_LoadCategoryLayers): reads the ctgl records into 260-byte runtime layer entries holding the layer id (+0) and name (+4).
- V (loader sub_140528260, SeadConfig_LoadBuses): creates one 320-byte runtime Audio::Bus per config bus; output route +4 and send bus ids +6..+9/count +10 are resolved against the bus table, volume +12 and send volumes +16.. are copied, and effect records are built from the bus records.
- V (data): categories: music, se, voice and UI hang directly under SubMaster; env hangs under se; SubMaster and movie are roots. Category layers: five named layers 0..4; the engine also accepts two built-in layer ids not present in the file: -2 = 'SDebug' and -3 = 'SUserConfig' (SoundCommand_ProcessQueue).
- V (data): bus routing in the stock file: Master output 0xFF; BGM_Analysis/SE_Analysis/VOICE_Analysis are 0xFE analysis sinks with one effect; BGM routes to Master and sends to BGM_Analysis; SpeedChange_SE and NormalSpeed_SE route to Master and send to SE_Analysis; VOICE_Reverb routes to Master and sends to VOICE_Analysis; SpeedChange_VOICE and NormalSpeed_VOICE route to VOICE_Reverb. SpeedChange_SE, VOICE_Reverb and SpeedChange_VOICE each carry one effect.
- V (game wiring): the five settings sliders in GameSoundManager_SetVolumeSlider map to category ids 1 (music), 2+4 (se+env), 3 (voice), 5 (UI) and 0 (master/default) on layer 'SUserConfig'; slider 4 also copies its value to the movie player's volume at +1504. SoundManager_Update sends SeadEvent_Switch events 2/4 when the fast-forward mode changes and 0xB while the jingle list is active.

## Referenced by

- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md), [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)

## Notes

All counts, names, ids, parents and routing values come from the stock sead.config; the 16-byte extra blocks and the effect payload are recorded as observed bytes/fields, not as a full schema.

## Open questions

? the meaning of the u16 at config category +6/+10 (the loader does not read them), the byte +11 of a bus header, the three non-table chunks' internal records, and the exact meaning of effect records; ? how the 16 evt records' on/off payloads are interpreted by the sound engine.
