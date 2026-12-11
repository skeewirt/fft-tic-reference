# UIModalRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 28-byte record that UIModal_BuildRecords builds from a UIModal row (nxd 333).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="array"></a>`0x0` | array | `int32[4]` | V | The row's dword array (the data at row + dword +0x0C, count at row +0x10) copied in; the room is four dwords. |
| <a id="index"></a>`0x10` | index | `int32` | V | The row's running index, 1-based. |
| <a id="row_dword_8"></a>`0x14` | row_dword_8 | `int32` | V | The row's +8 dword (read at 0x1400FDEB2); group-like ids in the stock rows (100, 101, 200, ...). |
| <a id="row_byte_0x14"></a>`0x18` | row_byte_0x14 | `uint8` | V | The row's byte +0x14 (read at 0x1400FDED9). |

## Behavior

- V: the list header holds the record count (qword at +0) and the records follow at +8; the list is sorted by sub_1400FEDF8 and a parallel dword array (+904 count, +912 values) is resized to the count.

## Notes

Written by UIModal_BuildRecords. No consumer of the records was identified, so the meaning of the three row values stays open.

## Open questions

? who reads the record list.
