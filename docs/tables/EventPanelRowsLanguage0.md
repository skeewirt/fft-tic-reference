# EventPanelRowsLanguage0

- **Kind:** table
- **Area:** [Event system](../areas/event-system.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x1407B4A00`
- **Rows:** 13 rows of 56 bytes
- **Keyed by:** picture number
- **Read by:** [ChapterPicture_Show](../functions/ChapterPicture_Show.md), [EventPanel_PickRow](../functions/EventPanel_PickRow.md)
- **Row layout:** [EventPanelRow](../structs/EventPanelRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The full screen pictures of the event instruction 0x7D (chapter titles, Game Over, the ending) for language 0. Verdict: designer-data.

## Behavior

- V: used when the text language is 0, otherwise EventPanelRowsDefault is; the same 13 rows with the same files, only the place of the chapter titles differs

## Notes

Our names. Tags: V.

## Open questions

None recorded.
