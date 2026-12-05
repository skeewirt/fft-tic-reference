# SceneUnit_FaceToward

- **Address:** `0x140204CDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_FaceToward(SceneUnitSlot *scene, SceneUnitSlot *other)`
- **Callers:** sub_14026A7B8 (three sites), BattleAct_NoEffectStep
- **Callees:** SceneObject_FindByUnitIndex, SceneObject_FindBySlot, Unit_SetTile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a scene unit toward another scene unit, or toward a target tile when other is null.

## Behavior

- V: does nothing for a null scene. With other: the direction is the difference of the two scene positions (words +76 / +80); with no other: toward the target tile of the unit's record (28 x tile + 14 on both axes) when the record's byte +426 is 5, else toward the scene object whose unit index is the record's byte +427 (nothing when it is absent).
- V: it acts only when the scene's flag dword +348 has none of 0x80074 set, +458 is not 440 and the difference is not zero.
- V: the facing word (+124) = the angle of the difference quantised to four directions (the angle in 1/4096 turns - 512, & 0xC00), and Unit_SetTile writes the facing (the word >> 10, 0..3) of the unit record; a unit with a linked scene object (+300 & 3) gets the same facing there.

## State touched

- Calls: [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Unit_SetTile](Unit_SetTile.md)

## Notes

Read in the decompilation. Name is ours.

## Open questions

None recorded.
