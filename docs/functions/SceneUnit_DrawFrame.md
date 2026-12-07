# SceneUnit_DrawFrame

- **Address:** `0x14026AE1C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char SceneUnit_DrawFrame(void *scene, void *layer, uint16_t frame, uint16_t sequence)`
- **Callers:** SceneUnit_StepSequence, SceneUnit_UpdateMotion, SceneUnit_SyncSpriteFromPool, SceneObjects_DrawAll, sub_1401FD8EC, sub_1401FDA8C
- **Callees:** SceneUnit_FrameRecord, SceneUnit_BuildExtraPageList

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a battle unit's body piece list for one frame of its sprite: the frame's pieces, their sheet page and palette, and the frame's angle.

## Behavior

- V: takes the frame's record from SceneUnit_FrameRecord and does nothing when there is none.
- V: writes into the layer's piece list (layer +0x40): the piece count (list +3, record byte 0 & 7, plus 1; at most 8), the angle (list +12) = tbl_SpritePieceAngles[record byte 0 >> 3], the palette word (list +6) = the scene unit's +22.
- V: for a frame below the first dword of the layer's frame table (layer +0x20; 84 in the type-1 human table) the page word (list +4) is the scene unit's +20 with the record's flag bits 0x60, and each piece becomes 7 bytes: x, y (signed, from the unit's ground point), width and height (g_CharaRectSizeTable by the piece's size code, times 8), source column times 8, source row times 8 plus the scene unit's byte +134, and the flip bits (piece word >> 13 & 6) with the record's flag bits 0x61.
- V: a piece of size code 14 is written as two pieces of 48 x 24 (the lower one first, the upper one flagged 0x80), except for sprite ids 0x41 and 0x49 (the code tests (id - 0x41) & 0xF7).
- V: for a frame from that count up (the attack page) the list is built by SceneUnit_BuildExtraPageList with page 4 when the unit is the first owner of an extra sprite page (g_ExtraPageOwner) and 5 when it is the second; a unit that owns neither gets no new pieces.
- V: frames 0xD2 and up are built by SceneUnit_BuildExtraPageList too, with page 4, or 5 when the sequence is 600 or more.
- V: sprite ids 0x9B..0x9E (the code tests the byte id + 101 against 3) use the page word 0xB.
- V: so one piece list holds pieces of one page only: a frame cannot mix the base page and the attack page.
- V (seen live 2026-12-02): a record put at the spare frame number 0xB6 of the type-1 table (three pieces of the attack page) was drawn as a body frame when a sequence showed frame 0xB6.

## State touched

- Calls: [SceneUnit_FrameRecord](SceneUnit_FrameRecord.md), [SceneUnit_BuildExtraPageList](SceneUnit_BuildExtraPageList.md)

## Referenced by

- Called by: [SceneObjects_DrawAll](SceneObjects_DrawAll.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md), [SceneUnit_UpdateMotion](SceneUnit_UpdateMotion.md)
- Observed behaviours: [AFrameAngleTurnsTheWholeBody](../behaviors/AFrameAngleTurnsTheWholeBody.md), [AOneColourRowMakesASilhouette](../behaviors/AOneColourRowMakesASilhouette.md), [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md), [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md)

## Notes

Read whole in IDA (2026-12-02). The frame record: byte 0 = (pieces - 1) & 7 | angle index << 3, byte 1 = flags, then 4 bytes a piece: x, y, and a word = column | row << 5 | size code << 10 | flips << 14.

## Open questions

? what dword_142E80178 switches (with it set every piece is written as a fixed 128 x 128 placeholder).
