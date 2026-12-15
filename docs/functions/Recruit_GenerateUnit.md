# Recruit_GenerateUnit

- **Address:** `0x140275310`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int Recruit_GenerateUnit(uint8_t *save, unsigned int kind)`
- **Callers:** sub_14027528C (one new recruit, called by GameState_ResetParty and Party_EggUpkeep), Guild_MakeCandidates (the Warriors' Guild's 15 recruit candidates)
- **Callees:** Unit_RollStartingStats, sub_140279328, SaveRecord_StampJoinOrder

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a fresh save record with a newly generated unit: identity marker, starting job, birth sign, Brave and Faith, stat accumulators, equipment and sprite palette.

## Behavior

- V: in the per-job loop job index 17 is skipped for flag 0x40 and 18 for 0x80 (the compares at 0x1402755AD and 0x1402755B9): no starting JP and no level. The loop writes 0x11 to the level byte of every pair it reaches (+0x74 + index / 2), so after it the game clears the skipped job's nibble: 0x80 gives byte +0x7D = 0x01 (Dancer 0, Mime 1, at 0x140275649), 0x40 byte +0x7C = 0x10 (index 16 level 1, Bard 0, at 0x140275652).
- V (seen live 2026-11-30, called directly into a spare buffer, raised for a test so that job 76 (Knight): is refused to units with 0x40 and Bard is not): kind 1 (flag 0x40) came out with level bytes 11 01 11 .. (Knight 0, Bard 1), kind 0 (0x80) with .. 11 01 at the end (Dancer 0).
- V: `kind` 0 = male generic (marker 0x80, job 74, flag byte +4 = 0x80), 1 = female generic (marker 0x81, flag 0x40), 3 = marker 0x82 with flag 0x20, job 74; any other value becomes 2 = a story unit (marker 1, job 1, flag 0x80).
- V: the starting job is always 74 (Squire) for kinds 0, 1 and 3; it is written before the stats and is not read by the roll.
- V: level byte +29 is 1 (the word at +28 is set to 256); Brave +30 and Faith +31 are each 40 + (31 * rand15 >> 15), so 40 to 70; kind 2 sets both to 70 (the jump at 0x14027542B lands on the Faith store with the same 70).
- V (live 2026-11-29): the Warriors' Guild's candidates come from here: with the Brave and Faith constants, the job byte and the level byte changed in memory (90 + 11, 5 + 6, job 77, level 10), three new candidates at Dorter were level-10 Archers with Brave 93..97 and Faith 5..10.
- V: birth sign byte +5 is 1 + (365 * rand15 >> 15), then the zodiac sign byte +6 comes from sub_140279328.
- V: Unit_RollStartingStats(accumulators at +32, +35, +38, +41, +44; kind) rolls HP, MP, SP, PA, MA; the row is the kind, so the roll depends on gender and not on the job.
- V: the equipment words at +14..+27 are seven 16-bit words copied from bytes 5..11 of the kind's 12-byte start row: kinds 0 and 1 = 157, 186, 255, 19, 255, 255, 255; kind 2 = 157, 186, 208, 19, 255, 255, 255; kind 3 = all 255 (255 means empty).
- V: when the flag byte +4 has bit 6 or 7 set (kinds 0, 1 and 2), each of the 20 generic jobs gets the same random 100..199 as current JP (word at +128 + 2i) and total JP (word at +174 + 2i), and the level byte +116 + i/2 is set to 0x11 (level 1 for both nibbles); the Bard slot (i = 17) is skipped for flag 0x40 and the Dancer slot (i = 18) for flag 0x80, and the bytes +124 / +125 are then set to 0x10 / 0x01, so a female unit has no Bard level and a male unit no Dancer level.
- I: the dword at +560 is a name id: a base of 256 (male), 512 (female) or 768 (kind 3), 0 for the story kind, plus a random 0..255, redrawn until no live save record with the same marker holds it.
- V: returns the result of SaveRecord_StampJoinOrder on the record.

## State touched

- Calls: [Unit_RollStartingStats](Unit_RollStartingStats.md), [SaveRecord_StampJoinOrder](SaveRecord_StampJoinOrder.md)

## Referenced by

- Called by: [Guild_MakeCandidates](Guild_MakeCandidates.md)
- Observed behaviours: [BardDancerRefusedBySex](../behaviors/BardDancerRefusedBySex.md), [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [NameNumberReaders](../behaviors/NameNumberReaders.md), [WarriorsGuildCandidatesAreMadeEachVisit](../behaviors/WarriorsGuildCandidatesAreMadeEachVisit.md)
- Resolves registries: [NewUnitStartRows](../registries/NewUnitStartRows.md), [UnitIdentityIds](../registries/UnitIdentityIds.md)

## Notes

Guild_MakeCandidates draws the kind of each candidate from one random bit (0 or 1) and forces the other kind once 8 of one kind are made (V: at most 8 of either sex among the 15). The displayed level-1 stats of a male or female Squire follow from the roll and the Squire row (M = 100, 75, 100, 90, 80): male HP 30 or 31, MP 10 or 11, SP 6, PA 4, MA 3; female HP 28 or 29, MP 11, SP 6, PA 3, MA 4 (computed from the formula in Unit_ComputeStats, not read from a running game).

## Open questions

? the item names of ids 157, 186, 208 and 19 were not looked up.
