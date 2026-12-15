# Guild_MakeCandidates

- **Address:** `0x1402EFBE0`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Guild_MakeCandidates(void)`
- **Callers:** Guild_ScreenAction
- **Callees:** sub_140275254, SaveRecord_RenumberJoinOrder, sub_1401E8AF4, Recruit_GenerateUnit, PartyUnit_BuildFromRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the Warriors' Guild's 15 recruit candidates: save-shaped records of 564 bytes at 0x1408E6CB0, each a new level-1 generic unit, about half of them men and half women.

## Behavior

- V: it first calls sub_140275254 (the first free save record, -1 when none: read in its callers); when that is negative nothing is made and the records keep what they held. The free record's number goes into every candidate's +1 (the record it would join into).
- V: then SaveRecord_RenumberJoinOrder, then a loop over a counter from 0 whose test (at 0x1402EFCD9, counter below 15) comes after the body: 15 records.
- V: each record's kind (Recruit_GenerateUnit's kind: 0 man, 1 woman) is one random bit: the xorshift128 state sub_1401E8AF4 returns, stepped once, and (2 x the new word) >> 32. Two counters keep the men and the women made; the test at 0x1402EFC29 makes the rest women once 8 men are made (the kind is then the men's count minus 7, which is 1), and the test at 0x1402EFC33 makes the rest men once 8 women are made: every list is 8 men and 7 women or 7 and 8.
- V: per record: +1 = the free save record, +3 = 0, Recruit_GenerateUnit(record, kind) with qword_14184A8E0 replaced by qword_14184A8E8 for the call (restored after), then the dword at +7, the word at +11 and the byte at +13 = 0, then PartyUnit_BuildFromRecord(record, index), which builds display record index of g_PartyUnits from it.
- V: the records hold no other state between visits: in the image each of the 15 holds 0xFF at +290, +292 and +293 and zero elsewhere, and Recruit_GenerateUnit writes a record without clearing it first.
- V (read in the callers' code): Guild_ScreenAction calls it on the Recruit page only while the gate byte 0x142FEC54A is 0 (its state 13 clears it, the call sets it), so the list is made once per visit and a hire does not remake it.
- V (seen live 2026-12-15, the loop count and the two caps changed in the instructions for a test to 10 and 5 / 5, the records given room): ten generic candidates came first on the Recruit page, five men and five women, the order of the sexes at random; with 20 and 10 / 10, twenty, two of them with the same name (the name draw checks the save records, not the other candidates).
- V (seen live 2026-12-15, with room for 54 records and the loop count 54): the Recruit page listed 54 and scrolled, but entries 51 to 54 drew as black silhouettes: the list screen it shares with the roster has figures for 50 units (the party's most, shown as 13/50).

## State touched

- Calls: [SaveRecord_RenumberJoinOrder](SaveRecord_RenumberJoinOrder.md), [Recruit_GenerateUnit](Recruit_GenerateUnit.md)

## Referenced by

- Called by: [Guild_ScreenAction](Guild_ScreenAction.md)

## Notes

The record layout is the first 564 bytes of a save record (Recruit_GenerateUnit). The display records it builds are the party's (g_PartyUnits / g_PartyUnitRecords, 54 of them): the Recruit page draws the candidates through the same list screen as the roster.

## Open questions

None recorded.
