# File formats

Layouts of the game's file formats (described, never copied): headers, records, string pools.

44 records. Format of a record: [kinds/format.json](../../kinds/format.json). Data: [data/formats.jsonl](../../data/formats.jsonl).

| Name | Extension | Summary |
|---|---|---|
| [AdditionalKerningFile](AdditionalKerningFile.md) | `.ker` | The extra-kerning resource named by a .fnt descriptor: a 40-byte KEIF header with two section sizes and a record count, followed by the two sections. |
| [BattleFrameFile](BattleFrameFile.md) | `shp` | A classic battle frame file (battle_<kind>_shp.bin): a header, 208 plain frame offsets and 208 water-variant offsets, and the frame records that place up to eight pieces of the 256 x 488 classic sprite sheet. |
| [BattleResumeImage](BattleResumeImage.md) | `.sav` | The payload of a resume entry of `autoenhanced.png`. |
| [BattleSequenceFile](BattleSequenceFile.md) | `seq` | A classic battle sequence file (battle_<kind>_seq.bin): two header words, 256 sequence offsets into one copied block of frame and command bytes. |
| [BattleWepFile](BattleWepFile.md) |  | fftpack/unit/battle_wep_spr.bin (85,504 bytes): the held-weapon picture and the attack-effect pictures of battle, each with its own palettes. |
| [BookScript](BookScript.md) |  | How a book of the Reading Materials is played: a list of steps, each a run of 4-byte commands. |
| [ClassicTextList](ClassicTextList.md) | `.mes` | `fftpack/text_sys/9999_sys_*.<lang>.mes` (English in pack `0002.en.pac`): the Classic mode's name lists, one entry per id, each entry ended by the byte 0xFE, in the Classic character code (not UTF-8). |
| [ConfigCategoryTable](ConfigCategoryTable.md) | `.nxd` | `configcategory.nxd` (nxd 249): the tabs of the settings screens; `config_items` are the rows of a tab and `name_text` its title. |
| [ConfigItemTable](ConfigItemTable.md) | `.nxd` | `configitem.nxd` (nxd 250): one row per setting of the settings screens. |
| [ConfigScreenLayout](ConfigScreenLayout.md) | `.uib` | `ffto_config_enhanced_ver02.uib` and `ffto_config_parts.uib` (pack 0008): the layout of the settings screen and its row, switch, select and slider parts. |
| [EffectAnimations](EffectAnimations.md) |  | Section 1 of a battle effect file: the sprite animations. |
| [EffectEmitters](EffectEmitters.md) |  | Sections 3 and 4 of a battle effect file: the particle emitters and the curves they follow. |
| [EffectFile](EffectFile.md) |  | One battle effect: a header of 10 dword offsets, nine sections the effect code reads, and the texture section last (two palette banks and a 4-bit picture). |
| [EffectFrameSets](EffectFrameSets.md) |  | Section 0 of a battle effect file: the frame sets of its sprites. |
| [EffectSoundTracks](EffectSoundTracks.md) |  | An effect file names its sounds in three places: three sound tracks in section 7 say when, a slot list in section 6 says which value, and section 8 gives the cue base. |
| [EffectTimeline](EffectTimeline.md) |  | Section 7 of a battle effect file: 6,280 bytes in every game effect, read through g_EffectCameraBlock (and g_EffectTimelineTracks = + 8). |
| [EvtchrBlock](EvtchrBlock.md) |  | One event character sprite: a pose library of one character (or a prop set) for story scenes, with its own sequences, frame records, 16 palettes and a 4-bit picture. |
| [FontDescriptorFile](FontDescriptorFile.md) | `.fnt` | SDF UI font descriptor (system/graphics/font2/<name>.fnt in 0007.pac): a 0x40-byte metrics header, the atlas and kerning-resource paths, then one flat 65536-entry BMP code-point-to-glyph table, 32-byte glyph records... |
| [HeldItemFrameFile](HeldItemFrameFile.md) |  | fftpack/unit/battle_wep1_shp.bin and battle_wep2_shp.bin: the frames a held item (weapon, shield) is drawn with, per animation type. |
| [HeldItemSequenceFile](HeldItemSequenceFile.md) |  | fftpack/unit/battle_wep1_seq.bin and battle_wep2_seq.bin: the sequences the held-item sprite layer plays (a body sequence starts one with 0xFF 0xF2 01 n). |
| [ItemHelpToken](ItemHelpToken.md) |  | The 0x6800-tagged text id that asks for an item's help string: kind 13, index = item id. |
| [ItemIconPath](ItemIconPath.md) | `.utexpt with .tex` | The two per-item picture paths: a detail picture (Icon table row 12) and a list picture (row 13), both formatted from the item id and both texture-parts URIs. |
| [ManualSaveEntry](ManualSaveEntry.md) | `.bin` | The `fftsave.bin` entry of `enhanced.png` (and of `classic.png`): one flat image of the 50-slot save cache, 50 x 40,164 bytes behind a 16-byte header. |
| [MapAnimFile](MapAnimFile.md) | `.bin` | The picture animations of a battle map (bg/anims/map_NNN_anim.bin): up to 32 animations of nine tracks of 900 steps. |
| [MapBlock](MapBlock.md) |  | A battle map's directory, 4096 bytes in the numbered files: 20-byte records that name the map's resource files for each state of the scene, followed by the commands that set the map up. |
| [MapMeshFile](MapMeshFile.md) | `.bin` | The HD model of a battle map (bg/meshes/map_NNN_mesh.bin): faces with their corners, normals, pictures, the part they belong to, the tile they stand on and the camera views they are hidden from. |
| [MapResourceFile](MapResourceFile.md) |  | One resource file of a battle map: 49 offsets and the data behind those that are set. |
| [MessageFontFile](MessageFontFile.md) | `font/font.bin` | Legacy event and scene message font: 2912 fixed 35-byte glyph records with no header. |
| [NxdMultiKeyIndex](NxdMultiKeyIndex.md) | `.nxd` | The index of a double or triple keyed nxd file (header byte 8 = 2 or 3): sets by key1, per set an array (double) or children by key2 with their leaves (triple), and one flat entry table of every row sorted by the key... |
| [NxdSingleKeyHeader](NxdSingleKeyHeader.md) | `.nxd` | The header bytes of an nxd file that the game's loader (NxdTable_BindRows) reads for a single-key table, and the contiguous-keys flag that decides whether a key is read by position or searched. |
| [NxdSingleKeyRows](NxdSingleKeyRows.md) | `.nxd` | The row area of a single-key nxd file (header byte 8 = 1, byte 9 = 1 or 2): the entry table, the rows and the string pool, and how a row refers to its strings and arrays. |
| [PanzerTextFile](PanzerTextFile.md) | `.pzd` | `nxd/text/<group>/<name>.<lang>.pzd` (packs `0004.<lang>.pac`; groups scenario, battlelines, battlevoice, unitlines, unitvoice, facilitylines, facilityvoice, movie): the Enhanced game's spoken and story lines, one... |
| [ResumeEntry](ResumeEntry.md) | `.sav` | One entry of `autoenhanced.png`: a 16-byte entry header, a 340-byte payload header, then a body that is either the 40,164-byte save work copy (kind 0, the world and main form) or a 668,112-byte battle snapshot... |
| [SavePngContainer](SavePngContainer.md) | `.png` | A game save file: an ordinary PNG whose private `ffTo` chunk carries a `UMIF` container. |
| [SeadConfigFile](SeadConfigFile.md) | `.config` | Driver configuration for the SEAD sound engine (sound/driverconfig/sead.config, 8,912 bytes): a 'scnf' container with 13 chunks for the category tree, mixer buses, category layers, events, effect presets, curves and... |
| [SoundBankSab](SoundBankSab.md) | `.sab` | SEAD sound bank (tag sabf, version 2): every sound effect, music track, voice line and movie soundtrack of the game. |
| [SoundCommandStreams](SoundCommandStreams.md) | `.sab` | The two small command lists inside a sound bank. |
| [SpriteSheetEntries](SpriteSheetEntries.md) | `(g2d entries)` | The sprite data of a unit look: two HD sheet entries, the classic sprite file and its palette rows. |
| [tec](tec.md) | `.tec` | Shader technique file (for example uirender.tec): a 0x70-byte header, then one payload holding the selector, program-state, program, shader-index, descriptor, binding and string tables, the DXBC bytecode blobs and... |
| [TextId](TextId.md) |  | A 16-bit text id in two fields: the top 5 bits select one of 32 string pools, the low 11 bits index the strings inside that pool. |
| [TexturePartFile](TexturePartFile.md) | `.utexpt` | The part file that names the texture a UI atlas part shows and gives each part's rectangle (ui/ffto/<screen>/textureparts/<name>.utexpt). |
| [TitleMenuLayout](TitleMenuLayout.md) | `.uib` | `ui/ffto/title/ffto_title_enhanced.uib` (pack 0008), the layout of the Enhanced title menu: nine components, of which `Menu` carries the row layouts the add-on plays by name. |
| [TitleScreenLayout](TitleScreenLayout.md) | `.uib` | `ffto_title_enhanced.uib` (pack 0008): the title screen behind the menu: backdrop, logo, version, copyright and the `Menu` component with its six buttons. |
| [UiLayoutFile](UiLayoutFile.md) | `.uib` | A layout of the Enhanced interface: the components of a screen (panels, buttons, lists) and in each its tree of nodes, with place, size, look and what each kind shows. |
