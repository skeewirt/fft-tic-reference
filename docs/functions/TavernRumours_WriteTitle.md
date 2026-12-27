# TavernRumours_WriteTitle

- **Address:** `0x1401A00E4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long TavernRumours_WriteTitle(void *page, void *textNode)`
- **Callers:** sub_14019E9BC (through the page's table)
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the word over the tavern's rumour list into its text node.

## Behavior

- V: slot 31 of UIAddonFFTOBarGossipMain's second table (0x14070C818); no direct call.
- V: when the node's row (+248) is not 1857 (nxd.UI, "Rumors") it becomes 1857 and byte +316 asks for a new layout; returns 1857.
- V: called once, by sub_14019E9BC when the page is made; the text node is part Text00 of the list's component Title.

## Notes

Was sub_1401A00E4.

## Open questions

None recorded.
