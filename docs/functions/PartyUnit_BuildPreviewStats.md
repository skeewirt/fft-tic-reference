# PartyUnit_BuildPreviewStats

- **Address:** `0x140286FEC`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int64_t PartyUnit_BuildPreviewStats(uint8_t *out_a, uint8_t *out_b, int record, int16_t job, const uint16_t *items, const uint8_t *abilities)`
- **Callers:** sub_140287118
- **Callees:** memset, UnitWork_BuildPreview, PartyUnit_FillFromWork

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills two small stat blocks with what a party unit would have after a job, equipment or ability change, through UnitWork_BuildPreview and PartyUnit_FillFromWork.

## Behavior

- V: for a record index below 54 it builds a work record with UnitWork_BuildPreview(work, record, job, items, abilities) and turns it into a party menu layout on the stack with PartyUnit_FillFromWork(work, stack, save record).
- V: it copies 34 bytes of that layout (its first 32 bytes and the word at +32) to the second output and 64 bytes from a later part of it to the first output.
- V: for an index of 54 or more both outputs are cleared and it returns 0.

## State touched

- Calls: [UnitWork_BuildPreview](UnitWork_BuildPreview.md), [PartyUnit_FillFromWork](PartyUnit_FillFromWork.md)

## Notes

Whole function read (297 bytes). Which menu fields the two blocks hold was not traced.

## Open questions

? the fields of the two output blocks; ? sub_140287118's role (the preview screens that call it).
