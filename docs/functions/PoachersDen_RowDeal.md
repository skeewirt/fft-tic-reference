# PoachersDen_RowDeal

- **Address:** `0x1401AFB88`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachersDen_RowDeal(void *den, int *out, int row, char buy)`
- **Callers:** PoachersDen_OnCommand, sub_1401AEEF0
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers what a deal on one row of the Den is: item, quantity, total and poach id.

## Behavior

- V: out[0] the item, out[1] the quantity, out[2] quantity x price (row +32 to process, +36 to sell), out[4] the poach id.

## Notes

Was sub_1401AFB88.

## Open questions

None recorded.
