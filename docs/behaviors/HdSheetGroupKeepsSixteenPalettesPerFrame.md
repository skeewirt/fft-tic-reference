# HdSheetGroupKeepsSixteenPalettesPerFrame

- **Kind:** observed behaviour
- **Scope:** engine (battle unit drawing, Enhanced HD)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [HdSheetGroup_ClaimClutEntry](../functions/HdSheetGroup_ClaimClutEntry.md), [sub_140260CF0](../functions/sub_140260CF0.md), [HdSheetGroups_ClearUsedMarks](../functions/HdSheetGroups_ClearUsedMarks.md), [g_HdSheetGroups](../globals/g_HdSheetGroups.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One HD sheet group keeps at most 16 different CLUT words in a frame. Units of one look share a group and each has its own word, so 17 drawn units of one look cannot all keep their own colours.

## Behavior

- V: HdSheetGroup_ClaimClutEntry searches the group's 16 entries for the word, else takes a free one, and returns 0 when all 16 hold other words (0x14041E482).
- I: the 17th word of a frame then draws with entry 0's colours. Not seen in play; the stock game draws at most 16 units.

## Open questions

None recorded.
