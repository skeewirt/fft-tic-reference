# UiAnim_DrawFrame

- **Address:** `0x140342070`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UiAnim_DrawFrame(UiAnimState *anim, void *out)`
- **Callers:** sub_140342008, sub_140343110
- **Callees:** sub_1403406E8, sub_1402CCD48

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances one widget animation by a frame and draws the sprite pieces of the frame set the current step names.

## Behavior

- V: the animation state holds a sequence index (+4); the sequence list table (0x140693A50) gives a list whose first dword is the step count and whose later dwords carry a frame set id in the low 16 bits and the step duration in the high 16 bits.
- V: the step counter (+16) increases each draw (unless a global pause bit, bit 27 of the world state dword, is set and the widget's own flag 0x800 is clear); when it reaches the step's duration the step number (+12) advances (wrapping to 0 at the end of the list) and the counter restarts; a duration of 0xFFFF holds the step for ever.
- V: the frame set pointer comes from the language's frame set table: language 0 uses 0x1406935E0, language 2 uses 0x140693E60, language 3 uses 0x1406942D0, every other language 0x140694740.
- V: for each piece (count from the frame set's first dword) the code turns the two piece dwords into one textured quad with the widget's screen offset; the frame sets for ids 41 and 42 use two extra offset lists (at 0x14071E9A0 and 0x14071E9A8) when they have four pieces.
- I: this is the draw step of the animated cursor and icon widgets.
- V: the script table at 0x140693A50 (123 pointers) holds scripts in the opening script format; each frame's low half is a frame set id 0..141. A frame set is a 12-byte header and 8-byte cells drawn last to first: cell dword bits 0..7 x + 128, 8..15 y + 128, 16..23 palette row, 24 / 25 flip vertically / horizontally, 26 8-bit texture, 27 keep own palette, 28..29 blend mode, 30 semi-transparent, 31 hidden; the second dword is height, width, v, u (WidgetFrameSet, WidgetFrameCell).
- V: with the instance flag 0x20 set the blend bits 28..30 come from the instance. A frame set of exactly 4 cells with id 41 or 42 takes its cells' x / y from the lists at 0x14071E9A0 and 0x14071E9A8 instead of the cell bytes.
- V (seen live 2026-12-04): it runs every frame (60,533 calls in one traced session) but its quads never reach the screen: with its call of UiSprite_QueueQuad at 0x14034238B skipped, a battle and the world map drew identical screenshots.

## State touched

- Reads: [WidgetFrameSet](../structs/WidgetFrameSet.md), [WidgetFrameCell](../structs/WidgetFrameCell.md)

## Referenced by

- Called by: [WorldMap_DrawPlaceLabel](WorldMap_DrawPlaceLabel.md)
- Observed behaviours: [ClassicDrawingPathIsNotShownInEnhanced](../behaviors/ClassicDrawingPathIsNotShownInEnhanced.md)
- Reads tables: [FrameSetsDefault](../tables/FrameSetsDefault.md), [FrameSetsLanguage0](../tables/FrameSetsLanguage0.md), [FrameSetsLanguage2](../tables/FrameSetsLanguage2.md), [FrameSetsLanguage3](../tables/FrameSetsLanguage3.md)

## Notes

Read: the whole function; the piece dword bits and the two offset lists are now read (see above).

## Open questions

?: which widgets the 123 scripts belong to (not shown in the Enhanced game as played); 55 to 101 are the labels of the old map's places (WorldMap_DrawPlaceLabel).
