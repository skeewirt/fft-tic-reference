# SaveRecord_StampJoinOrder

- **Address:** `0x140279508`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void SaveRecord_StampJoinOrder(uint8_t *record)`
- **Callers:** AfterBattle_StoreUnits, Recruit_GenerateUnit, sub_140227458, Battle_InitScene
- **Callees:** sub_14027959C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a save record that a unit just joined its two order numbers (one past the highest each live record holds) and clears its trailing 3 x 88-byte block.

## Behavior

- V: sets byte +291 to 0; byte +290 to one past the highest +290 among the live save records (+1 not 0xFF; 0xFF values skipped); byte +292 to one past the highest +292 the same way.
- V: then sub_14027959C: byte +293 = 0xFF, and three 88-byte blocks from +294 are cleared and each initialised by sub_140279640 with a string constant.
- V (read in the callers' code): AfterBattle_StoreUnits calls it on the record a new guest was just stored into; Recruit_GenerateUnit, Party_JoinFlaggedUnits' loop (sub_140227458) and Battle_InitScene on the records of units that join.
- V (seen live 2026-12-13, Sand Rat's Sietch won): a guest stored into guest record 52 had +290 and +292 changed after the store.
- I: +290 and +292 are join-order counters (the latest unit to join has the highest).

## Referenced by

- Called by: [Party_JoinFlaggedUnits](Party_JoinFlaggedUnits.md), [Recruit_GenerateUnit](Recruit_GenerateUnit.md)

## Notes

The name is ours (the database label was sub_140279508).

## Open questions

? what reads +290 and +292 (a roster order, the Chronicle?).
