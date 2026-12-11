# ChapterPictureFromChapterFile

- **Kind:** observed behaviour
- **Scope:** engine (chapter title pictures)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [ChapterPicture_Show](../functions/ChapterPicture_Show.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A ChapterFile row tells the chapter intro whether to show a chapter picture and which picture index to use.

## Behavior

- V: row byte +4 (picture) = 1 makes the routine create the chapter-picture add-on and load the chapter's .tex and .clut files; byte +5 (chapter) is passed to sub_14013BE7C once the add-on is ready.
- M: rows 8..11 are the four chapters that have a picture.

## Open questions

? the exact use of the picture index in sub_14013BE7C.
