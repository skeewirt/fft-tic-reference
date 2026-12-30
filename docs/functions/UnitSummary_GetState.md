# UnitSummary_GetState

- **Address:** `0x1402C17F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int UnitSummary_GetState(const int16_t *header, const int16_t *middle, const uint8_t *block)`
- **Callers:** sub_1402C1628, sub_1402C185C, sub_1402BBBCC, sub_1402C20F0, sub_140207AA0
- **Callees:** Job_IsHiddenFromTree

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the state of a party unit for the Status, Job and Equipment screens: free to change, a guest, a monster, away on an errand and so on.

## Behavior

- V: the party unit's menu record comes in three copied parts: the header holds the job word at +2, the middle the word of the record's +62 at +14, the block starts at the record's +112.
- V: the tests run in this order: block +0 bit 0x04 answers 1; block +247 (the record's +359, the save record's +286: away on an errand) not 0 answers 4; the word middle +14 above 0 (the unit's first command is one of the monsters', sets 176 to 223: PartyUnit_FillFromWork) answers 2; a job Job_IsHiddenFromTree holds back answers 3; job 93 (Mime) answers 5; else 0.
- V: sub_1402C1628 writes the answer to byte +0 of the unit summary, which the Status screen keeps at +7264, and sub_1402C185C to +692 of the detail panel; sub_1402BBBCC hands it to the Status screen's top level (state 1000), where the page Combat Sets is held back for 1, 2 and 3 and another page takes its place for 4.
- V: Party_GetSlotState answers the same questions for the lists with codes of its own (-4, -2, -3, -3, -6 and 1).

## State touched

- Calls: [Job_IsHiddenFromTree](Job_IsHiddenFromTree.md)

## Notes

Whole function read. Seen live: the card of a unit away on an errand refuses each row with its message.

## Open questions

None.
