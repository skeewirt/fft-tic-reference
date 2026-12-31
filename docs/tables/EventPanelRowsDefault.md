# EventPanelRowsDefault

- **Kind:** table
- **Area:** [Event system](../areas/event-system.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x1407B4720`
- **Rows:** 12 rows of 56 bytes
- **Keyed by:** panel row number (the number stored in the 0x7D task block)
- **Read by:** [EventPanel_PickRow](../functions/EventPanel_PickRow.md)
- **Row layout:** [EventPanelRow](../structs/EventPanelRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Rows of the event instruction 0x7D: the chapter titles (rows 0 to 6), a wait (7) and rows that open nothing (8 to 11); for every language except language 0. Verdict: designer-data.

## Behavior

- V: EventPanel_PickRow: row = table[56 x row number]; the first dword (kind) decides: 0 opens the row through the event window, 1 queues it with EventPanel_QueueAndWait, any other opens nothing
- V: before that ChapterPicture_Show is called with the row number (the picture of nxd.ChapterFile)
- V (seen live 2026-12-31): read as the title of Chapter 1 came up in event 8
- I: 12 rows (672 bytes): the 112 bytes after them begin 2, -1, 12 and hold no pointers. V: the row number is not checked

## Notes

Our names. Tags: V, I count. Corrected 2026-12-31: it was counted as 14 rows of unknown use.

## Open questions

- ?: what the layout pointers of a row are still used for in Enhanced
