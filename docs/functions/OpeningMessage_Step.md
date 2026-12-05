# OpeningMessage_Step

- **Address:** `0x14039DF20`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void OpeningMessage_Step(void)`
- **Callers:** OpeningTask_4
- **Callees:** EventThread_Yield, Input_TestAction, memset, sub_1401D80A8, sub_14033EA08, sub_140380020, sub_14039E43C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of the opening's message pages: fetches the current page, loads the page's background image when the page asks for one, reveals the lines column by column and moves on when the page is done or skipped.

## Behavior

- V: the pages come from the set pointer in qword_1418775C0; the page range dword_141877594 holds the current page in its low half and the end (exclusive) in its high half (Opening_LoadMessageSprites stores the range 0 to 12, end exclusive).
- V: of the page header only bytes 0..2 are read: line count (word_14187759A), texture page x (bits 0..3, word_14187759C) and y (bit 4, word_14187759E), and the page kind byte; the page's line records give each line's texture row and width.
- V: page kind high nibble 0x10: before the page the opening background image (low nibble + 2) is loaded through sub_140380020 and the reveal map cleared; kind 0x20: wait for the loader, then run the column reveal effect (word_141878BA0); kind 0: a plain page.
- V: per line the reveal counter word_1418775BC counts up to the line's width (word_1418775AC[line]); the input action 2048 (Input_TestAction) sets the skip flag 0x20; the fade states use the flags 0x10, 0x08, 0x01 and 0x02.
- V: the line count is not bounds-checked: line i writes its row to word 0x1418775A0 + 2i and its width to the word 14 bytes further (word 0x1418775AE + 2i, reached through a register offset), so an eighth line would reach word_1418775BC (the reveal counter).

## State touched

- Calls: [EventThread_Yield](EventThread_Yield.md), [Input_TestAction](Input_TestAction.md), [sub_1401D80A8](sub_1401D80A8.md)
- Reads: [OpeningMessagePage](../structs/OpeningMessagePage.md), [OpeningMessageLine](../structs/OpeningMessageLine.md)

## Notes

Structure of a page: OpeningMessagePage (records_colresearch_c3_p.py). Name is ours.

## Open questions

? what sub_14033EA08 and sub_1401D80A8 do for the step (not followed).
