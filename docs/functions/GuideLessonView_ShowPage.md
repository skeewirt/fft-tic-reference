# GuideLessonView_ShowPage

- **Address:** `0x1401A789C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GuideLessonView_ShowPage(void *view, unsigned page)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, UITable_GetRowByKeys, sub_14028C394, sub_1401A7A60, sub_1401A968C, GuiImage_SetIconById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows one page of an open guide lesson: its heading, text and first icon.

## Behavior

- V: Guide row of the open guide id (the view at +3968); GuidePage row (Guide guide_page, +0x10, page index): title (+0x14) to the node at +2232, text (+0x10) through sub_14028C394 into the text at +2536.
- V: when the page's icon list (icons, +0x8 count +0xC) is non-empty, its first icon is set at +2264.
- V: then the page arrows (sub_1401A7A60, sub_1401A968C with 51 or 52); the page count comes from sub_1401A6D7C / sub_1401A7E4C (UITable_GetRowCount(188, set)).

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md), [GuiImage_SetIconById](GuiImage_SetIconById.md)

## Notes

Name is ours. The column offsets (title +0x14, icons +0x8 / +0xC) are reached through the row pointer the GuidePage lookup returns, not as literal operands of this body.

## Open questions

None recorded.
