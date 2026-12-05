# ItemHelp_BuildPageText

- **Address:** `0x1402A0E58`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `bool ItemHelp_BuildPageText(void *ctx, int page, char *out, ItemRef *item)`
- **Callers:** EquipDetail_SetHelpText
- **Callees:** Item_BuildAttributeLines, sub_14029F7C8, sub_1400FA7AC, EquipDetail_BuildCategoryLines

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the text of one help page of an item (page 0 its attribute lines, pages 1 and 2 its status category lines) and says whether any text came out.

## Behavior

- V: page 0: an item reference whose kind (+8) is 5 goes to sub_14029F7C8 with its id, any other to Item_BuildAttributeLines.
- V: pages 1 and 2: a request record (first dword 3, group filter +52) is filled by sub_1400FA7AC from the id and the reference's byte +8, then EquipDetail_BuildCategoryLines writes up to 584 bytes with +52 = 2; byte +56 = 1 (leave group 2 out) on page 1 and 0 (only group 2) on page 2.
- V: other pages build nothing; returns whether the output string is non-empty.
- I: kind 5 references carry an ability id: sub_14029F7C8 is what sub_1402A21B0 uses for kind-1 abilities.

## State touched

- Calls: [Item_BuildAttributeLines](Item_BuildAttributeLines.md), [sub_1400FA7AC](sub_1400FA7AC.md), [EquipDetail_BuildCategoryLines](EquipDetail_BuildCategoryLines.md)

## Referenced by

- Called by: [EquipDetail_SetHelpText](EquipDetail_SetHelpText.md)

## Open questions

None recorded.
