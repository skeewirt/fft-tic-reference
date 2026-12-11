# g_ErrandRow

- **Kind:** global
- **Address:** `0x140D49430`
- **Area:** [Errands](../areas/errands.md)
- **Type:** `uint16[23]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The errand record the last Errand_LoadRecord call filled: the 23 record bytes widened to words, with words 8 and 10 replaced by entries of the blob's 16-bit table.

## Behavior

- V: Errand_LoadRecord copies the 23 bytes of record row errand number into the words (0x1402CCDC4); words 8 and 10 are then rewritten from the table whose offset is header entry 1.
- V: word readers: 0 category, 2 type, 4 number (Errand_Start), 6 and 7 the fewest and most days (Errand_BuildBoardEntry, board entry +0x150 and +0x154), 8, 10 and 12, 16 name text id, 18, 20 treasure pool, 22 bonus kind (Errand_RollBonusLoot) and 24 gil tier; the odd words hold the record bytes 1..11 widened and are the other columns of the record.

## Notes

The array holds more than 23 words when read by the callers listed on Errand_LoadRecord; the record layout is struct ErrandRecordRow.

## Open questions

None recorded.
