# SaveRecord_RenumberJoinOrder

- **Address:** `0x140279470`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void SaveRecord_RenumberJoinOrder(void)`
- **Callers:** UnitWork_StoreToSaveSlot, Guild_MakeCandidates
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Renumbers the join-order byte +292 of every live save record 0, 1, 2 ... in the order of the values they hold, closing the gaps a unit that left made.

## Behavior

- V: walks the 54 save records repeatedly; each pass takes the live record (+1 not 0xFF) with the smallest +292 not yet taken and gives it the next number from 0; free records are skipped.
- V (read in the callers' code): UnitWork_StoreToSaveSlot calls it after every store of a unit into a save record, and Guild_MakeCandidates when it makes the guild's recruit candidates.
- V (seen live 2026-12-13): a write watch on a save record's +292 caught this function (0x1402794F4) at the end of a won battle; after a unit was dismissed, a direct call moved the +292 of the records behind it down (0x0e -> 0x0d, 8 -> 7).
- I: with SaveRecord_StampJoinOrder (one past the highest for a unit that joins) it keeps +292 a dense join order.

## Referenced by

- Called by: [Guild_MakeCandidates](Guild_MakeCandidates.md)

## Notes

The name is ours (the database label was sub_140279470).

## Open questions

? what reads +292 (see SaveRecord_StampJoinOrder).
