# g_HeldItemSpriteTables

- **Kind:** global
- **Address:** `0x140D37390`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

two blocks of 6208 bytes for the sprite layers of held items, each a frame table (4160 bytes) followed by a sequence table (2048 bytes, 256 pointers to sequence bytes: pose and wait pairs and 0xFF commands). A battle unit's layer 1 reads the first block. In a frame table the words at 2 x animation type give the type's first frame (40 for the sword types, 245 for the spear types, seen live) and the record pointers start at +64 (EquipSprite_BuildPieces). Filled when a battle loads (seen live 2026-12-02: pointers written into the tables were the stock ones again in the next battle)

## Referenced by

- Observed behaviours: [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md)

## Open questions

None recorded.
