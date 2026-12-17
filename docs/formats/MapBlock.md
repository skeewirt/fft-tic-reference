# MapBlock

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [Map_LoadBattleData](../functions/Map_LoadBattleData.md), [MapBlock_LoadTask](../functions/MapBlock_LoadTask.md), [MapBlock_StepCommand](../functions/MapBlock_StepCommand.md), [MapBlock_LoadStateFile](../functions/MapBlock_LoadStateFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle map's directory, 4096 bytes in the numbered files: 20-byte records that name the map's resource files for each state of the scene, followed by the commands that set the map up.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="variable"></a>+0 | variable | `u16` | V | The scene variable of the state: 34, 48 or 112 in the stock blocks. |
| <a id="state"></a>+2 | state | `u16` | V | Bits 0..11 the value of that variable, bits 12..14 the weather (variable 35), bit 15 night (variable 36). |
| <a id="compare"></a>+4 | compare | `u8` | V | 1 equal, 2 below, 3 above (MapBlock_TestCondition); every stock file record uses 1. |
| <a id="kind"></a>+5 | kind | `u8` | V | 23 a texture page (131,072 bytes), 46 the main resource file, 47 a file laid over it, 48 a file for another state, 49 one that is never read. From 0x80 on: a command. |
| <a id="file_number"></a>+8 | file_number | `u32` | V | The numbered file, or the marker 0xFEEDBACC: then +12 is an index into the map's list (struct MapResourcePair). |
| <a id="size"></a>+12 | size | `u32` | V | Bytes to read, or the index. |

## Behavior

- V (data): 123 of the maps 0..127 have a tile grid. Stock count over all blocks: 697 texture pages, 107 main files, 28 of kind 47, 700 of kind 48, 1600 of kind 49.
- V (data): 35 maps keep more than one version of their tile grid, one per state (a gate open or shut).
- V (data): a file record's remaining bytes are filler: 0x3334 at +6 and 0x6655, 0x8877 at the end on all 3,132 of them; so are those of the commands. The 1,600 records of kind 49 name real files that are never read: the loader takes kinds up to 48.
- V: commands: 133 no weather, 134 weather, 136 rain, 137 snow (behaviour MapWeatherKind); 128, 135 and 138 do nothing. 131 and 132 set the point the battle camera looks at and its angles (BattleCamera_SetPointAndAngles) and 139 a flag above bit 6 of dword_140D3A830: no stock block has one. All weather commands run whatever state they name; the last one holds.
- V (data): states asked for: variable 34 = 0 or 1, 48 = 0 to 5, 112 = 0 to 4 (the crystals of a Deep Dungeon floor), each with weather and night.
- V (data): the Japanese numbered pack holds the same files, one fewer: from 899 on a file's number is one lower. The map resource files are identical in both; the blocks of maps 120 to 124 differ.

## Referenced by

- Observed behaviours: [MapWeatherKind](../behaviors/MapWeatherKind.md)

## Open questions

None recorded.
