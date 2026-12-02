# ABattleUnitDrawsFourSpriteLayersInItsOrderRow

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_Draw](../functions/SceneUnit_Draw.md), [SceneUnit_DrawList](../functions/SceneUnit_DrawList.md), [SceneUnit_UpdateMotion](../functions/SceneUnit_UpdateMotion.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md), [tbl_SceneSlotPermutations](../globals/tbl_SceneSlotPermutations.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle unit's sprite is up to four piece lists: the body and three more layers (the held item is layer 1). Each layer has a 72-byte state in the scene unit (the body at +0x1F8, the others at +0x240, +0x288 and +0x2D0). SceneUnit_Draw draws them in the order of the unit's row of tbl_SceneSlotPermutations, the earlier entry on top, and draws a layer whenever its active word is set; a layer's list is rebuilt only while its tick counter runs.

## Behavior

- V (code read): a layer state: +0 active (word), +2 mode (word), +4 sequence, +6 position in it, +8 the frame shown, +10 tick counter, +18 base wait, +20 frame offset, +22 loop counter, +0x20 frame table, +0x28 sequence table, +0x30 its piece list (the body's list pointer is at +0x40).
- V (code read): SceneUnit_UpdateMotion clears the active word of layers 1..3 when a new motion starts; each tick, a layer whose active word and counter are both non-zero counts down and at 0 runs EquipSprite_BuildPieces. Sequence command 0xFF 0xF2 a b sets layer a's sequence b, active word 1 and counter 1.
- V (code read): EquipSprite_BuildPieces writes the list's page word, palette word and pieces only in mode 1 (page 9, the row of the held item's strip added to each piece) and mode 2 (page 8); in any other mode it writes only the piece count and the angle. A layer sequence ends with 0xFF 0xFE, which clears the active word.
- V (code read): SceneUnit_Draw walks the four entries of the unit's order row (the word +26, set by sequence command 0xFF 0xE2 n): 0 = the body's list, k = layer k's list when its active word is not 0.
- V (seen live 2026-12-02): the earlier entry of the row is drawn on top. Under row 0x11 (3, 2, 0, 1) a unit's fist covered the guard of the sword placed in it; under 0x17 (3, 2, 1, 0) the sword covered the fist.
- V (seen live 2026-12-02): layer 3 of a human unit (idle in every stock motion watched) with its active word set to 1, its counter 0 and a list of one piece of the sheet's base page (page and palette words as in the body's list, the piece's row plus the unit's byte +134) drew that piece every frame, behind the body under row 7 (1, 0, 3, 2), while the body showed an attack-page frame: a raised casting arm on a thrusting body.
- V (seen live 2026-12-02): layer 1 with its active word 1, its counter 0 and a list written by a test (page 9, the body's palette word + 0x80, one sword picture, an angle of 307 or 512) drew the held sword at that place and angle; a plain weapon attack on the unit's next turn drew its stock swing again.
- V (code read): every list is drawn with the unit's draw flags, so the facings the game draws mirrored mirror all layers alike; a piece's own flip bits flip its picture only.
- V (code read): the angle word of a list (+12, 1/4096 of a turn) turns its pieces about the unit's ground point; EquipSprite_BuildPieces negates it when the unit's draw flags have bit 0x02.

## Open questions

? what layer 3 is used for by the game (I: layer 2 is the slash streak of a swing); ? the rider and mount order in SceneUnit_Draw.
