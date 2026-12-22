# UnitSpritesTakeTheirTablesByTwoKindNumbers

- **Kind:** observed behaviour
- **Scope:** engine (battle and menus)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SpriteFrames_TableForSprite](../functions/SpriteFrames_TableForSprite.md), [SpriteSeq_TableForSprite](../functions/SpriteSeq_TableForSprite.md), [CharaRender_DrawFrame](../functions/CharaRender_DrawFrame.md), [SpriteFrameFile_Parse](../functions/SpriteFrameFile_Parse.md), [SpriteSequenceFile_Parse](../functions/SpriteSequenceFile_Parse.md), [g_SpriteFrameTables](../globals/g_SpriteFrameTables.md), [g_SpriteSeqTables](../globals/g_SpriteSeqTables.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which frames and which sequences a unit sprite is drawn with come from two kind numbers of its look; the game's looks use eight pairs, and a battle keeps only one sequence table for all kinds from 5 up.

## Behavior

- V (data): the pairs (frame kind, sequence kind) with their files in the numbered pack: (0, 0) files 46 and 53, most people and the goblins; (1, 1) 47 and 55, the robed; (2, 2) 48 and 57, the chocobos; (3, 3) 49 and 58, most monsters; (4, 4) 50 and 59; (3, 5) 49 and 60; (6, 6) 51 and 61; (7, 7) 52 and 62. The files 54 and 56 (a second pair of sequences for kinds 1 and 3) are read by nothing.
- V: a battle sprite gets its tables from SpriteFrames_TableForSprite and SpriteSeq_TableForSprite; a kind of 5 or more takes the one table at the end, which is loaded for the battle.
- V: the menus' figures choose at 0x1400CD8EB: the frame kind below 5 picks one of the renderer's five tables (3,336 bytes each), any other the sixth at renderer +0x4128. Their frame number is the dword at figure +0xB838, their look the word at +0xB840; their movements are the rows of nxd.CharAnimSeq0..7 by the sequence kind.
- V (seen live 2026-12-22): a goblin and Ramza on one field pointed at the same frame table, the human one; a bomb at the monsters'.

## Open questions

None recorded.
