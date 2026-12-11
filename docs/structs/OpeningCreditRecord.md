# OpeningCreditRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 24-byte record OpeningCredit_Start builds from each UIOpCredit row before it calls the start routine of the row's kind.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="text"></a>`0x0` | text | `char *` | V | The row's text string (row +8 offset, 0x1401C077A). | [OpeningCredit_Start](../functions/OpeningCredit_Start.md) |
| <a id="x_percent"></a>`0x8` | x_percent | `float` | V | Row +0xC as a float when non-zero (0x1401C0775); the handlers add (value / 100) x 1920 to the node's x (0x1401C29A4, 0x1401C26B8). | [OpeningCredit_Start](../functions/OpeningCredit_Start.md) |
| <a id="y_percent"></a>`0xC` | y_percent | `float` | V | Row +0x10 as a float when non-zero (0x1401C07A5); the handlers add (value / 100) x 1080 to the running y cursor (0x1401C297E, 0x1401C2691). | [OpeningCredit_Start](../functions/OpeningCredit_Start.md) |
| <a id="left_side"></a>`0x10` | left_side | `int32` | V | Row dword +0x18, or the previous row's value when it is 0 (0x1401C07CA); 1 selects the left-hand text part ('TextLine1' / 'NameL'), 0 the right-hand one (0x1401C2881, 0x1401C2531). | [OpeningCredit_Start](../functions/OpeningCredit_Start.md) |

## Notes

The record is 24 bytes; +0x14 is not set by the code read.

## Open questions

None recorded.
