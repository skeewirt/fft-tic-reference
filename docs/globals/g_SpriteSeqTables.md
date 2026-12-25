# g_SpriteSeqTables

- **Kind:** global
- **Address:** `0x140CF8740`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

five sequence tables of 2056 bytes, one per sequence group of the sprites (SpriteSeq_TableForSprite): a header qword and 256 pointers to the command bytes of sequences 0..255 (motion m = sequences 2m and 2m + 1). Filled when a battle loads (the exe holds 0xFF bytes there); every unit of one group reads the same table through its body layer (+0x220). Seen live 2026-12-01: the header's second dword 255 for the human sprites' table and 194 for a monster table; the pointers lead into the exe's data, where the sequence bytes were loaded. The header's first dword is the first sequence whose frames are on the sprite's second sheet (120 in the human table); SceneUnit_UpdateMotion loads the unit's extra sprite page only for a sequence from it up to the count

## Referenced by

- Observed behaviours: [MonsterSheetsShareOneFrameLayout](../behaviors/MonsterSheetsShareOneFrameLayout.md), [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md), [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Open questions

None recorded.
