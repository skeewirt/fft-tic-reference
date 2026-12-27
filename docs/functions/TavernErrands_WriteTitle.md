# TavernErrands_WriteTitle

- **Address:** `0x1401A1600`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long TavernErrands_WriteTitle(void *page, void *textNode)`
- **Callers:** sub_14019E9BC (through the page's table)
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the word over the tavern's errand list into its text node.

## Behavior

- V: slot 31 of UIAddonFFTOBarProfitMain's second table (0x14070C6B0); no direct call.
- V: when the node's row (+248) is not 1870 (nxd.UI, "Errands") it becomes 1870 and byte +316 asks for a new layout; returns 1870.
- V: called once, by sub_14019E9BC when the page is made; the text node is part Text00 of the list's component Title.

## Notes

Was sub_1401A1600.

## Open questions

None recorded.
