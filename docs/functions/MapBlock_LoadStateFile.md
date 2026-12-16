# MapBlock_LoadStateFile

- **Address:** `0x140252214`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapBlock_LoadStateFile(void)`
- **Callers:** EventScene_ServiceRequests
- **Callees:** SceneVar_Read, MapBlock_TestCondition, ResourcePool_AllocBlocks, MapResource_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the resource file of the map for the scene's present state while the map is already up (a gate that opens, rain that starts).

## Behavior

- V: takes the block's record of kind 46, then every record of kind 48 whose condition holds (the last one wins), reads that file into a block of 0x20000 bytes and returns 141 while it is being read.
- V: when the file is there it hands 16 rows of 16 colours to the colour table and frees the block; nothing else of the file is used.
- V: the colours are taken at the file's dword +68 times 4 (0x14025225E), though +68 holds a byte offset in every stock file (196), so it reads at 784.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [MapBlock_TestCondition](MapBlock_TestCondition.md), [ResourcePool_AllocBlocks](ResourcePool_AllocBlocks.md), [MapResource_Read](MapResource_Read.md)

## Referenced by

- Reads file formats: [MapBlock](../formats/MapBlock.md), [MapResourceFile](../formats/MapResourceFile.md)

## Open questions

? whether this path still runs in the Enhanced game.
