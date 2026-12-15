# Guild_RemoveHired

- **Address:** `0x1402EFD00`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `char *Guild_RemoveHired(void)`
- **Callers:** Guild_ScreenAction
- **Callees:** sub_140275254

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a hire: takes the hired candidate out of the Warriors' Guild's list (it moves to the end with no save record) and gives the others the next free save record and the next join order.

## Behavior

- V: the hired candidate is g_SelectedUnitIndex; it walks the candidates from 0x1408E6CB1 (their +1 byte) in steps of 564 to the end pointer 0x1408E8DBD (`lea` at 0x1402EFEF9), the 15 records.
- V: the hired record's +1 becomes 0xFF; every other record whose +1 is not 0xFF gets +1 = sub_140275254's result (the next free save record; 0xFF when none) and +292 = the hired record's +292 + 1.
- V: when a save record is still free, each record after the hired one is swapped with the one before it (564 bytes through a stack buffer), so the hired record ends last and the later candidates move down by one; with none free nothing moves.
- V (read in the callers' code): Guild_ScreenAction's display loop stops at the first record whose +1 is 0xFF, so a full party leaves an empty list; sub_1401ACAA4 and sub_1401ACD94 test candidate 0's +1 for the same thing.
- V (seen live 2026-12-15, the list given room for 50 records and the end pointer moved with it, 20 candidates): after hiring the last one, the Recruit page (reopened without leaving the guild) listed the other 19 in their order, each record's +1 the next free save record (14), every record after them 0xFF.

## Referenced by

- Called by: [Guild_ScreenAction](Guild_ScreenAction.md)

## Open questions

None recorded.
