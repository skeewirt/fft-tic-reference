# SceneUnit_UpdateMotion

- **Address:** `0x14026CAA4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_UpdateMotion(SceneUnitSlot *unit)`
- **Callers:** SceneObjects_StepStates
- **Callees:** SceneUnit_StepSequence, SceneUnit_LoadExtraPage, SceneUnit_DrawFrame, EquipSprite_BuildPieces, SceneObject_FindBySlot, MoveProgram_* (through g_SceneMovePrograms), sub_14026C4E8, sub_140261F60

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs a battle unit's sprite for one frame: starts the motion requested at +0x10, or counts down the running sequence's wait and steps it, and runs the unit's movement program.

## Behavior

- V: with no request (+0x10 = 0) it counts down the wait (+0x202); at 0 it calls SceneUnit_StepSequence, then the movement program whose number the unit holds (1..17) from g_SceneMovePrograms.
- V: a request is copied to +0x12 (the motion now played); the sequence becomes a per-facing base word + 2 x the request, and the mirror bits 0x02 / 0x04 of +0x18 are cleared and set again from the facing (tbl_SpriteDir16MirrorFlags).
- V: for a request below 501, before stepping the new sequence s, it reads the body sequence table's header: with s below the header's second dword (the sequence count) and s at or past its first dword (the first sequence whose frames are on the sprite's second sheet: 120 in the human table, seen live 2026-12-01), it finds the extra sprite page this unit owns or takes a free one (SceneUnit_LoadExtraPage); below the first dword it calls sub_14026C4E8 instead.
- V (seen live 2026-12-01): a sequence numbered past the table's count ran its commands but drew none of its second-sheet frames: the body stayed in the last first-sheet frame while the held weapon layer kept moving. With the count raised past that sequence the page was taken and the frames drew.
- V: it calls EquipSprite_BuildPieces for the held item's pieces of the frame.
- V: tbl_SpriteDir16MirrorFlags is read at two sites (0x14026CBAA, 0x14026CFB9): the unit's +0x18 is ANDed with 0xFFF9 and the whole 16-bit table word for the facing is ORed in, so bits other than 1 and 2 that the table sets stay on the unit (see SceneUnitDrawFlagBits).
- V: the motion argument of SceneUnit_DrawFrame (call at 0x14026CE28) is read from SpriteMotionByKind at the kind's column (0x14026CDF6 row 0 when the low bit of v26 is set, 0x14026CDFF row 1), through an image-relative displacement; the kind is byte +0 of the look's SpriteLookAttributes row (the frame kind: 0..4, 6 and 7 in stock, so columns 5 and 8..15 are never reached).
- V (2026-12-26): a pose of the second sheet needs one of the two extra pages. When neither is free the second page is taken from its unit, which goes back to its standing frame (0x14026CDBC); when that page belongs to no unit, the new unit waits.

## State touched

- Calls: [SceneUnit_StepSequence](SceneUnit_StepSequence.md), [SceneUnit_LoadExtraPage](SceneUnit_LoadExtraPage.md), [SceneUnit_DrawFrame](SceneUnit_DrawFrame.md), [EquipSprite_BuildPieces](EquipSprite_BuildPieces.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md), [MonsterSheetsShareOneFrameLayout](../behaviors/MonsterSheetsShareOneFrameLayout.md)
- Resolves registries: [SceneUnitDrawFlagBits](../registries/SceneUnitDrawFlagBits.md)

## Notes

Read in IDA (2026-12-01); was sub_14026CAA4. The struct fields are SceneUnitSlot +0x10 / +0x12 / +0x18 / +0x1FC / +0x202 / +0x220.

## Open questions

? what sub_14026C4E8 does with the page (I: it gives the unit's extra page back).
