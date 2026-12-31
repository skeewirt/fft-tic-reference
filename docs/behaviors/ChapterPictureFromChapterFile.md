# ChapterPictureFromChapterFile

- **Kind:** observed behaviour
- **Scope:** engine (chapter titles, Game Over, the ending)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [ChapterPicture_Show](../functions/ChapterPicture_Show.md), [EventPanel_PickRow](../functions/EventPanel_PickRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The event instruction 0x7D shows one of 13 full screen pictures; the ChapterFile row of the same number says whether Enhanced draws a picture of its own with it: for the first four pictures of the ending.

## Behavior

- V: the number is the operand of 0x7D: 0 to 6 a chapter title, 7 Game Over, 8 to 12 the pictures of the ending (files: table EventPanelRowsDefault).
- V: row byte +4 (picture) = 1 makes the routine create UIAddonFFTOChapterPicture; row byte +5 (chapter) is the number in its texture's name, ui/ffto/system/textureparts/c%d_uitx (UILoadTexturePath row 19). 0 loads no texture.
- V (data): rows 8 to 11 have picture 1 and the numbers 1 to 4; every other row has 0 and 0.

## Notes

Corrected 2026-12-31: rows 8 to 11 were taken for the titles of the four chapters.

## Open questions

None recorded.
