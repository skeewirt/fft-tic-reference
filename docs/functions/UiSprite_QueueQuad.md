# UiSprite_QueueQuad

- **Address:** `0x1403406E8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UiSprite_QueueQuad(void *staging, void *orderList, int slot)`
- **Callers:** UiAnim_DrawFrame
- **Callees:** sub_1403400B4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns one 24-byte staging block into a textured quad and links it into a draw ordering list.

## Behavior

- V: the staging block holds the flag dword (+0), x (+4), y (+6), width (+8), height (+10), the texture page word (+12), u (+14), v (+15), clut x (+16), clut y (+18) and an RGB triple (+20).
- V: draws nothing when the flag dword is negative (bit 31 = hidden).
- V: allocates a 136-byte quad from the pool qword_143846598, builds the four corners (flag bits 22 and 23 flip the u / v ends vertically and horizontally) and links the quad into the ordering list at orderList + 8, slot `slot`.

## Referenced by

- Observed behaviours: [ClassicDrawingPathIsNotShownInEnhanced](../behaviors/ClassicDrawingPathIsNotShownInEnhanced.md)

## Notes

Name is ours. The widget animation's cell dword layout: WidgetFrameCell (records_colresearch_c3_p.py).

## Open questions

? sub_1403400B4 (the allocation / link helper) was not read.
