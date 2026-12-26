# SceneUnit_Draw

- **Address:** `0x14026D200`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 SceneUnit_Draw(void *scene)`
- **Callers:** SceneObjects_DrawAll
- **Callees:** SceneUnit_DrawList, SceneObject_FindBySlot, sub_140266910, sub_14026D06C, sub_1400CB780, sub_140274D20, sub_1400D5800, sub_140262D90

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one battle unit: its body and its up to three other sprite layers, in the order of the unit's row of tbl_SceneSlotPermutations.

## Behavior

- V: does nothing for a unit whose body layer is not active (word +504 = 0) or whose slot (+312) is outside 1..383.
- V: walks the four entries of the row of tbl_SceneSlotPermutations the unit's word +26 names: entry 0 draws the body's piece list (pointer +568); entry k draws layer k's list (pointer +624 + 72 x (k - 1)) when that layer's active word (+576 + 72 x (k - 1)) is not 0.
- V: every list is drawn with the unit's draw flags (+24 xor the byte +341), so a mirrored unit mirrors all its layers alike.
- V (seen live 2026-12-02): the entry that comes earlier in the row is drawn on top: with row 0x11 (3, 2, 0, 1) the body covered the held item, with 0x17 (3, 2, 1, 0) the held item covered the body.
- V (seen live 2026-12-02): a layer whose active word was set to 1 and whose tick counter (+10) was 0 was drawn every frame from the bytes its list held: layer 3 with a list of one base-page piece (the page and palette words of the body's list) drew that piece behind an attack-page body frame under row 7 (1, 0, 3, 2).
- V (2026-12-26): after the test of the draw depth it asks SceneUnit_IsOnScreen (0x14026D2BA) and draws nothing for a unit that is off the screen.

## State touched

- Calls: [SceneUnit_DrawList](SceneUnit_DrawList.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [SceneObjects_DrawAll](SceneObjects_DrawAll.md)
- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md)

## Notes

Read in IDA (2026-12-02); the database called it DoScreenSave (a wrong library match). The unit modes of +300 & 3 (a rider and its mount) draw the partner unit between the layers.

## Open questions

? the rider / mount branch in full; ? what sub_140266910 draws when the byte +864 is set.
