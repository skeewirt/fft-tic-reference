# UnitPaletteRowsAreOnePerDrawingSlot

- **Kind:** observed behaviour
- **Scope:** engine (battle unit drawing)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [ClutBank_CopyRow](../functions/ClutBank_CopyRow.md), [ItemSprite_LoadPalettes](../functions/ItemSprite_LoadPalettes.md), [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md), [SceneUnit_RunPlacement](../functions/SceneUnit_RunPlacement.md), [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md), [UnitClut_TintRow](../functions/UnitClut_TintRow.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md), [HdLayer_BuildTextures](../functions/HdLayer_BuildTextures.md), [g_ClutManager](../globals/g_ClutManager.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Six banks of the palette manager hold one row per drawing slot (3, 4, 5, 6, 7 and 10), and the CLUT words of a unit's shadow, weapon and labels are derived from the unit's own word by a fixed step per bank.

## Behavior

- V: the row is the scene unit's slot byte (+8): bank 3 the shown colours, bank 4 the raw copy, banks 5 and 6 the held items (ItemSprite_LoadPalettes, 0x14026A3FA / 0x14026A414), bank 7 the status labels, bank 10 the placement colours. ClutBank_CopyRow does not bound the row; a bank has 16 rows, one per stock drawing slot.
- V: the other words come from the unit's CLUT word by addition: the shadow + 0x40 (0x140263103, in sub_140262D90), weapon pieces + a multiple of 0x40 by hand (0x14026C122, EquipSprite_BuildPieces), the label objects + 0x100 (0x14026F270). Consecutive banks are 0x40 apart, so a unit's rows must keep that spacing.
- V: HD sprites are coloured through the same words: HdLayer_BuildTextures reads the palette from the video memory shadow at the quad's CLUT word (0x14041662F), so tints and fades of these rows reach them.

## Open questions

None recorded.
