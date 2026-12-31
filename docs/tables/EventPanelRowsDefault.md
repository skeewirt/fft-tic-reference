# EventPanelRowsDefault

- **Kind:** table
- **Area:** [Event system](../areas/event-system.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x1407B46F0`
- **Rows:** 13 rows of 56 bytes
- **Keyed by:** picture number (the operand of the event instruction 0x7D; the same number is the key of nxd.ChapterFile)
- **Read by:** [ChapterPicture_Show](../functions/ChapterPicture_Show.md), [EventPanel_PickRow](../functions/EventPanel_PickRow.md)
- **Row layout:** [EventPanelRow](../structs/EventPanelRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The full screen pictures of the event instruction 0x7D: the chapter titles (rows 0 to 6), Game Over (7) and the five pictures of the ending (8 to 12); for every language except language 0. Verdict: designer-data.

## Behavior

- V: ChapterPicture_Show: loads the file of the row: below row 8 the name with .tex and with .clut behind it, from row 8 on the name as it is
- V: EventPanel_PickRow: the row's kind decides what follows: 0 the title of the chapter through the event window, 1 EventPanel_QueueAndWait (Game Over), any other nothing more
- V (data): rows 0, 1, 5 and 6 name fftpack/tex/chapter/chapter1, rows 2 to 4 chapter2 to chapter4, row 7 fftpack/tex/gameover/gameover, rows 8 to 12 fftpack/tex/end/end1.bin to end5.bin
- V: the row number is not checked
- V (seen live 2026-12-31): read as the title of Chapter 1 came up in event 8

## Notes

Our names, given before the use was known. Tags: V. Corrected 2026-12-31: the table begins 48 bytes earlier than was written here, at the file name of row 0, and has 13 rows, as nxd.ChapterFile has.

## Open questions

None recorded.
