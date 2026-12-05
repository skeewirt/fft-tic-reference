# OpeningCredit_Start

- **Address:** `0x1401C06F8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void OpeningCredit_Start(void *ui, int key)`
- **Callers:** MovieSubtitles_Step
- **Callees:** UITable_GetRowCount, UITable_GetRowByIndex, sub_1401C2814, sub_1401C24C4, sub_1401C0EBC, sub_1401C1214, sub_1401C14EC, sub_1401C17FC, sub_1401C1B4C, sub_1401C1E60, sub_1401C21B0, roundf

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the opening-credit entries of a UIOpCredit key.

## Behavior

- V: walks the UIOpCredit (table 316) rows of the key (UITable_GetRowCount / GetRowByIndex) and starts each by its kind (+0x4), a switch over the values 0x1E and up whose last case is 0x26 (reached by subtracting 0x1E, not as an immediate); each case calls its own start routine such as sub_1401C2814 .. sub_1401C24C4.

## State touched

- Calls: [UITable_GetRowCount](UITable_GetRowCount.md), [UITable_GetRowByIndex](UITable_GetRowByIndex.md)

## Notes

Read only as far as needed: the per-kind start routines are not decoded.

## Open questions

None recorded.
