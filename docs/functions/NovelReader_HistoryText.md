# NovelReader_HistoryText

- **Address:** `0x1401E198C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *NovelReader_HistoryText(void *pages, unsigned int page)`
- **Callers:** sub_1401E0BF4, sub_1401E0E18
- **Callees:** Novel_GetPageText, EventText_ParseCommands, sub_1401E1AD0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the text of a page for the reader's log, from the pages shown last or the book's table.

## Behavior

- V: pages = reader +88; its queue (+208) keeps the last texts by page number, four of them; one that is not there is taken from Novel_GetPageText, its commands cut out (EventText_ParseCommands), and kept.

## State touched

- Calls: [Novel_GetPageText](Novel_GetPageText.md), [EventText_ParseCommands](EventText_ParseCommands.md)

## Notes

Name is ours (was sub_1401E198C).

## Open questions

None recorded.
