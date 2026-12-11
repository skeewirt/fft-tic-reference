# ItemChemistRecords

- **Kind:** table
- **Area:** [Items and shops](../areas/items.md)
- **Storage:** Executable
- **Address:** `0x14080FB70`
- **Rows:** 16 records of 3 bytes (ids 0xF0..0xFF)
- **Keyed by:** item id - 0xF0 (kind 4)
- **Read by:** [sub_1402B8E04](../functions/sub_1402B8E04.md)
- **Row layout:** [ItemChemistRow](../structs/ItemChemistRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Formula, amount and inflict index of the chemist items (the Item-command items 240..253 and two more).

## Referenced by

- Observed behaviours: [ItemRecordBytesAndTheirReaders](../behaviors/ItemRecordBytesAndTheirReaders.md)

## Notes

Our names. Tags per member and behaviour line; read statically in the decompilation of the Enhanced executable.

## Open questions

None recorded.
