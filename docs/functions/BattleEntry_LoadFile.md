# BattleEntry_LoadFile

- **Address:** `0x140284098`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleEntry_LoadFile(void)`
- **Callers:** Party_RebuildFromBattleEntry, BattleLoad_StepFresh, sub_14030476C
- **Callees:** ResourcePool_AllocBlocks, GameData_ReadSectors

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the battle entry file that holds the current battle's unit entries: one of five files of the game data pack, chosen by the battle key.

## Behavior

- V: the battle key is the dword g_BattleEntrySource; key 0 loads nothing.
- V: keys 1..127 read file 224, 128..255 file 225, 256..383 file 226 and 384..511 file 227, each 81,920 bytes (128 keys x 640) into a 0x14000-byte block of ResourcePool_AllocBlocks; keys of 512 and above read 51,200 bytes (80 keys) of file 892 into a 0xC800-byte block.
- V: the block address goes to g_BattleEntrySource +8 (checked for null before the read); GameData_ReadSectors(file, 0, size, block) reads it from the game data pack (system/ffto/fftpack.bin, GameDataPack_Open).
- V: returns 1 in every case, so the callers' wait loops (EventThread_Yield until it succeeds) end at the first call.
- V (live read, 2026-11-29): during the load of a random battle (key 25), stopped at Battle_BuildEntryUnits, the 81,920 bytes at g_BattleEntrySource +8 were identical, all 128 blocks, to entry 224 of the language pack's data pack.
- V (live read): by deployment the block had been given back to the pool and held other data, so the entries can be read only between this load and the unit build.

## State touched

- Calls: [ResourcePool_AllocBlocks](ResourcePool_AllocBlocks.md), [GameData_ReadSectors](GameData_ReadSectors.md)

## Referenced by

- Called by: [BattleLoad_StepFresh](BattleLoad_StepFresh.md), [Party_RebuildFromBattleEntry](Party_RebuildFromBattleEntry.md), [sub_14030476C](sub_14030476C.md)
- Observed behaviours: [BattleEntryDataIsFiveFilesByKey](../behaviors/BattleEntryDataIsFiveFilesByKey.md)

## Notes

Replaces the older hand-written sheet TextKind25_LoadPool, which took the block for a text pool. M: in the pack, entry 892 is 49,280 bytes (77 keys); the read asks for 51,200, so keys 589..591 would read the start of the next pack entry (the stock scenario records use keys up to 585).

## Open questions

? when the block is given back to the pool (between the unit build and deployment).
