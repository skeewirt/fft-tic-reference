# GuideWindow_OnCommand

- **Address:** `0x1401A92B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GuideWindow_OnCommand(void **window, void *msg, int command)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, UITable_GetRowByKeys, sub_14028C358, sub_1401A921C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Command handler of the guide window (part read: the page-text commands).

## Behavior

- V: command 65537: reads the Guide row of the id at +256 and puts the text (+0x10) of its pages 0 and 1 into the two text blocks (sub_14028C358 at +48 and +152 of the window's block).
- V: command 65538 goes to sub_1401A921C.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md)

## Notes

Part read; other commands were not followed.

## Open questions

? the other commands.
