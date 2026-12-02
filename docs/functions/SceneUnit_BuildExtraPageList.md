# SceneUnit_BuildExtraPageList

- **Address:** `0x14026AB20`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char SceneUnit_BuildExtraPageList(void *scene, uint8_t *list, uint8_t *record, int16_t page)`
- **Callers:** SceneUnit_DrawFrame
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes a frame's pieces into a piece list for one of the two extra sprite pages (the attack page of the unit that is acting).

## Behavior

- V: the page word (list +4) = the page given (4 or 5) with the record's flag bits 0x60; the palette word (list +6) = the scene unit's +22.
- V: each piece: x, y, source column times 8, source row times 8 (no row base is added), width and height from g_CharaRectSizeTable times 8, flips with the record's flag bits 0x61.

## Referenced by

- Called by: [SceneUnit_DrawFrame](SceneUnit_DrawFrame.md)
- Observed behaviours: [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md)

## Notes

Read whole in IDA (2026-12-02); was sub_14026AB20.

## Open questions

None recorded.
