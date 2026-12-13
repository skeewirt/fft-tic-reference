# tbl_CharacterMessageRows

- **Kind:** global
- **Address:** `0x140680DB0`
- **Area:** [Unit data](../areas/unit-data.md)
- **Type:** `data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Rows of three character bytes, 73 rows (the walk ends at 0x140680E8B); the row a character byte is found in is added to a message base by AfterBattle_ListBraveFaithWarnings and AfterBattle_ListLeavingUnits. Stock rows: row n holds n + 1 three times for n = 0..71, then a row of zeros.

## Referenced by

- Read by: [AfterBattle_ListBraveFaithWarnings](../functions/AfterBattle_ListBraveFaithWarnings.md), [AfterBattle_ListLeavingUnits](../functions/AfterBattle_ListLeavingUnits.md)

## Open questions

None recorded.
