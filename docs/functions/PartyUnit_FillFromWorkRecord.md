# PartyUnit_FillFromWorkRecord

- **Address:** `0x140360048`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void PartyUnit_FillFromWorkRecord(UnitWork *c, PartyUnit *b)`
- **Callers:** 2
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a party record B from a work record C alone (the per-job arrays come from C).

## Behavior

- V: copies the unlock mask byte-swapped (C +159..161 -> B +120..122), learned bits, levels, JP and total JP in 16-byte blocks.
- V: fixes JP and total JP of the current job to at least the value it already had (two compares per word).
- V (2026-12-12 reading): the identity words of B come from C as words: +30 = C +2 (the save index; 0xFF for a unit without a save record), +34 = C +1 (the battle slot), +36 = C +3 (the job), +44 = C +1 again. So a B built here holds the battle slot where a B built from a save record (PartyUnit_FillFromWork) holds the save index (+44).
- V (seen live 2026-12-12): an enemy Knight's battle Status (battle slot 6) read +30 0xFF, +34 6, +36 76, +44 6 in the menus' record g_PartyUnits[9]; that record is a whole-record copy of the one this function filled (a different address).
- V (2026-12-25): B +64 (one weapon held in both hands) is worked out here by a copy of the test of Hands_IsTwoHandGrip on B +84 / +86, with C +154 bit 0x02 (Doublehand); that function is not called.
- I (2026-12-26): the battle slot stands three times in the menu record, in the words +0x0A, +0x22 and +0x2C, all from the battle record's byte +1; +0x71 is the unit's drawing slot, and no instruction was found that reads it from such a record.
- V (2026-12-26): in a battle the word +2 says whose unit it is: 1 the other side's, 2 a guest (3 while the Units screen is open), 0 the player's.

## Referenced by

- Called by: [BattleMenus_ListUnits](BattleMenus_ListUnits.md)
- Observed behaviours: [BattleRosterCopiesCarryTheBattleSlotAt44](../behaviors/BattleRosterCopiesCarryTheBattleSlotAt44.md), [DoublehandHidesTheOtherHand](../behaviors/DoublehandHidesTheOtherHand.md), [NameNumberReaders](../behaviors/NameNumberReaders.md)

## Open questions

None recorded.
