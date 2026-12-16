# MapBlock_LoadTask

- **Address:** `0x1402516BC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int MapBlock_LoadTask(int mapId, int a2)`
- **Callers:** BattleLoad_StepFresh, EventScene_ServiceRequests, sub_140202930, sub_14020D730, sub_14030476C
- **Callees:** Map_LoadBattleData, MapBlock_TestCondition, MapBlock_StepCommand, MapBlock_RunCommand, MapResource_Read, MapMesh_WritePictureCorners

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The map load task: reads a map's block, picks the files its requests name for the current state of the scene, loads them and runs the block's commands.

## Behavior

- V: a state machine called again until it is finished; the step is dword_140D8ECB0, the block is copied to unk_14114A4F0 as 20-byte records.
- V: the records whose kind byte (+5) is below 0x80 are file requests; a request is taken when MapBlock_TestCondition accepts its state word (+2) against the scene's: variable (+0) in bits 0..11, weather (variable 35) in bits 12..14, night (variable 36) in bit 15.
- V: kind 46 (the map's main resource file), kind 47 (one laid over it) and kind 23 (texture pages) are each looked up with that test; the accepted record is copied to a table by kind and its file read with MapResource_Read from the record's +6.
- V: a texture page whose record asks for state 0 of variable 34 or 48 is compared with the one loaded before, and read again only when it differs.
- V: the records from the first kind byte of 0x80 on are commands, run through MapBlock_StepCommand.

## State touched

- Calls: [Map_LoadBattleData](Map_LoadBattleData.md), [MapBlock_TestCondition](MapBlock_TestCondition.md), [MapBlock_StepCommand](MapBlock_StepCommand.md), [MapBlock_RunCommand](MapBlock_RunCommand.md), [MapResource_Read](MapResource_Read.md), [MapMesh_WritePictureCorners](MapMesh_WritePictureCorners.md)

## Referenced by

- Called by: [DeepDungeon_FinishLightChange](DeepDungeon_FinishLightChange.md), [DeepDungeon_StartLightChange](DeepDungeon_StartLightChange.md)
- Reads file formats: [MapBlock](../formats/MapBlock.md)

## Open questions

? the meaning of every step number and of the second argument.
