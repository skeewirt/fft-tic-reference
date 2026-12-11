# JobRowByteFortyEightIsCopiedToTheUnitAtBuild

- **Kind:** observed behaviour
- **Scope:** engine (job table)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [JobTable](../tables/JobTable.md), [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The last byte of the 49-byte job row is read when a unit's job state is built: it is copied to the unit work record and read from there by the dragon formulas, so it is not an unread byte.

## Behavior

- V: UnitWork_ApplyJobRow loads row byte +48 (a plain displacement of 0x30 on the row pointer, 0x140276DE0) and stores it at unit work +398 (0x140276DE3); bytes +46 and +47 go to +399 and +400.
- V: a census of the functions that name the job table directly does not see this read, because the row pointer is passed on: the row readers must be followed through the functions that receive a row pointer.

## Open questions

? what the stock values 1..16 stand for (118 rows hold 0).
