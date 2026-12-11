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
- V: gated by byte +41 of the ui's sub-object and sub_1401C0EBC; per row builds a 24-byte record (structure OpeningCreditRecord): +0 the text string (row +8 offset, 0x1401C077A), +8 the float of row +0xC when non-zero (0x1401C0775), +12 the float of row +0x10 when non-zero (0x1401C07A5), +16 the row dword +0x18 or the previous row's value when 0 (0x1401C07CA).
- V: the kind (row +4, 0x1401C07DC) selects the start routine (registry OpeningCreditKinds); the default case only adds a fixed 54 to the y cursor at *(ui+64)+84. The row dwords +0x14 and +0x1C are 0 or 1 in the data and no code reads them.
- V: in the handlers record +8 becomes a horizontal offset of (value / 100) * 1920 added to the node x (sub_1401C2814 0x1401C29A4 / 0x1401C29BF, sub_1401C24C4 0x1401C26B8 / 0x1401C26D3), record +12 a vertical step of (value / 100) * 1080 added to the running y cursor (0x1401C297E / 0x1401C2989, 0x1401C2691 / 0x1401C269C), and record +16 equal to 1 selects the left-hand text part ('TextLine1' / 'NameL'), 0 the right-hand one (0x1401C2881, 0x1401C2531).
- M: the row dword +0 is 1 on exactly the four rows whose text is empty and 0 on the other 51; no code reads it.

## State touched

- Calls: [UITable_GetRowCount](UITable_GetRowCount.md), [UITable_GetRowByIndex](UITable_GetRowByIndex.md)
- Writes: [OpeningCreditRecord.text](../structs/OpeningCreditRecord.md#text), [OpeningCreditRecord.x_percent](../structs/OpeningCreditRecord.md#x_percent), [OpeningCreditRecord.y_percent](../structs/OpeningCreditRecord.md#y_percent), [OpeningCreditRecord.left_side](../structs/OpeningCreditRecord.md#left_side)

## Referenced by

- Resolves registries: [OpeningCreditKinds](../registries/OpeningCreditKinds.md)

## Notes

Read only as far as needed: the per-kind start routines are not decoded.

## Open questions

None recorded.
