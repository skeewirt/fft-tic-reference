# SpriteLook_LoadStep

- **Address:** `0x14026F698`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int SpriteLook_LoadStep(void)`
- **Callers:** sub_14030476C
- **Callees:** ResourcePool_AllocBlocks, GameData_ReadSectors, SpriteFrameFile_Parse, SpriteSequenceFile_Parse, HeldItemFrames_Parse, HeldItemSequences_Parse

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of loading the files every unit sprite of a battle is drawn from: frames, sequences, the held items' and the attack effects' frames and sequences, and the weapon picture.

## Behavior

- V: g_LookLoaderState holds the group (first dword), the step (second: 0 allocate and start the read, 1 wait, 2 parse) and the file within the group (third).
- V: group 0 is the frame files (SpriteFrameFile_Parse into g_SpriteFrameTables, 834 dwords a table), group 1 the sequence files (SpriteSequenceFile_Parse into g_SpriteSeqTables, 514 dwords a table), groups 2 to 5 the held items' and effects' frames and sequences, group 6 the classic file 71 (86,016 bytes), group 7 file 72 (34,816 bytes).
- V: each file is read by its number and size with GameData_ReadSectors, from one of two tables a group: one for Japanese (language 0), one for every other language.

## State touched

- Calls: [ResourcePool_AllocBlocks](ResourcePool_AllocBlocks.md), [GameData_ReadSectors](GameData_ReadSectors.md), [SpriteFrameFile_Parse](SpriteFrameFile_Parse.md), [SpriteSequenceFile_Parse](SpriteSequenceFile_Parse.md), [HeldItemFrames_Parse](HeldItemFrames_Parse.md), [HeldItemSequences_Parse](HeldItemSequences_Parse.md)

## Notes

Our name (IDB: sub_14026F698).

## Open questions

None recorded.
