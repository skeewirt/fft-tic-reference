# NamedCharactersShowNoJobCard

- **Kind:** observed behaviour
- **Scope:** engine (Status panel, job change screen)
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [JobRecord_FillIconAndGenericFlag](../functions/JobRecord_FillIconAndGenericFlag.md), [sub_1402C185C](../functions/sub_1402C185C.md), [JobChange_FillUnitEntry](../functions/JobChange_FillUnitEntry.md), [JobTree_FillJobRecords](../functions/JobTree_FillJobRecords.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Status panel draws a job card only for a unit whose own job is Squire 74 (a generic unit): the panel's fill asks JobRecord_FillIconAndGenericFlag in mode 0 with the unit's own job, which sets the 'not a generic job' byte whenever that job is not 74, and the panel then draws no card. The game's story jobs have no card anyway: their job types name Icon 0, and Ramza's, Delita's and Argath's own Squire jobs share the generic Squire's job type 1.

## Behavior

- V (code read): JobRecord_FillIconAndGenericFlag(out, record, mode): out +0 = the card's Icon row (JobType row of the record's job, its male or female card by the sign of record +8), out +4 = mode 1: the job is not 74..93; mode 0: record +4 (the unit's own job) is not 74.
- V (traced live 2026-12-12): switching units on the Status screen calls sub_1402C185C, which calls it in mode 0 with record +0 = the job, +4 = the own job derived from byte +2 of the unit block it is handed (128 / 129 -> 74, 130 -> the job, else that byte); JobChange_FillUnitEntry does the same for the job change screen; JobTree_FillJobRecords uses mode 1.
- V (seen live 2026-12-13): that block byte is not the save record's character byte for Ramza: with the save record's +0 = 1 and job 3 (Gallant Knight), and again with +0 = 3, the block read 80 00 03 and the mode-0 record read job 3, own job 3, sex 0x80, so his own job followed his job, not the character byte 1. A generic male unit (0x80) in job 3 had the byte clear and drew the card of job 3's job type, the generic Squire's.
- V (data): JobType rows 2 (Holy Knight) and 7 (Sword Saint) name Icon 0 for both cards; jobs 1, 2 (Ramza's Squire), 3 (Gallant Knight), 4 (Delita's Squire) and 7 (Argath's Squire) have job type 1, the generic Squire's.
- V (seen live 2026-12-12): Ramza's Status panel showed no card while a generic Knight's showed his.
- V (seen live 2026-12-12, the byte cleared for a unit in its own job): the panel drew that job's card for Ramza in his own Squire job, so the byte alone hides it; a generic unit (marker 0x81) in story job 5 had the byte clear (its own job reads 74) and drew the card its job type names.
- V (code read + seen live 2026-12-12): the Change Job grid's popup card follows the hide byte of JobTree_FillJobRecords's mode-1 call per cell (record +0 = the cell's job, +4 = Party_GetUnitJobId, the unit's own job, +8 the sex byte): a generic job's cell (74..93) shows its card for any unit, Ramza's own Squire cell (job 1) shows none; with the byte cleared on that cell the popup drew the card its job type names. JobRecord_FillIconAndGenericFlag has three callers: sub_1402C185C and JobChange_FillUnitEntry (mode 0) and JobTree_FillJobRecords (mode 1).

## Open questions

None recorded.
