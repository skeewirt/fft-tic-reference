# GuideTipView_ShowPage

- **Address:** `0x1401A8864`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GuideTipView_ShowPage(void *view, unsigned page)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, UITable_GetRowByKeys, sub_14028C394, sub_1401A89C8, sub_1401A968C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows one page of an open guide tip window: its heading and text.

## Behavior

- V: as GuideLessonView_ShowPage for the view at +3680: title (+0x14) at +2232, text (+0x10) through sub_14028C394 at +2248; no icon is set; the arrows use sub_1401A89C8 and sub_1401A968C.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md)

## Notes

Name is ours. The title column (+0x14) is reached through the row pointer the GuidePage lookup returns.

## Open questions

None recorded.
