# ChronicleCharaList_FillCell

- **Address:** `0x140176604`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ChronicleCharaList_FillCell(void *list, int index)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the name and icon of one cell of the Chronicle character list.

## Behavior

- V: the node 'text_name' gets the plain name of the pair's LoreDictionary entry; the 'ImageIcon' node (kind 2) gets +248 = the row's image_part (+0xC) when it is non-zero.
- V: an image node's +248 is the part index in the image's part table (GuiImage_SetIconById writes the same field from an Icon row +0xC).

## Open questions

None recorded.
