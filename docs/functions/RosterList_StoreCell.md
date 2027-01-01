# RosterList_StoreCell

- **Address:** `0x14011ACDC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void RosterList_StoreCell(uint8_t *list, const uint8_t *cell)`
- **Callers:** RosterCell_RefreshUnit
- **Callees:** sub_140297D6C, sub_14011C940

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores a roster cell's record in the roster list and shows it in the list's own cell.

## Behavior

- V: the record is 328 bytes; its page is the dword +176 (only page 0 is taken), its place the byte +180. The pages are 4752 bytes apart; a page's records are a vector at +4928 (begin) and +4936 (end).
- V: a place past the vector's end is not stored; the cell is then shown from the record given (sub_14011C940).

## Notes

Was sub_14011ACDC. Read in the disassembly (2027-01-01).

## Open questions

None recorded.
