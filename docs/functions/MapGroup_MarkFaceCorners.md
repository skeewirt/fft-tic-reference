# MapGroup_MarkFaceCorners

- **Address:** `0x140254F48`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapGroup_MarkFaceCorners(int group)`
- **Callers:** EventWork_RunCommand (command 152, for groups 1 to 8)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes group's bit in the two corner lists and sets it on every corner the group's faces use.

## Behavior

- V: MapModel_TakeGroupBit on the corner list at dword_14080C5C0 and on the one at dword_14080C610 gives the group's entries (bit 1 << group, cleared from every corner first).
- V: with the second list's entry, the bit is set on the corners named in the faces' second records: 3 a textured triangle (word +6 of each 8-byte slot from 0x140DC6CC0) and 4 a quad (from 0x140D8ECC0), over the group's start and count (group record x 168 from 0x14114B1B0).
- V: with the first list's entry, MapModel_MarkCorners over the group's textured triangles, textured quads, plain triangles and plain quads (records at 0x14116B740, 0x141183740, 0x140DAECC0, 0x14114B740).

## Notes

The record arrays named are reached as a word into them (word_140DC6CC6, word_140D8ECC6) or as the image base plus an offset; their starts are not literals in the body.

## Open questions

None recorded.
