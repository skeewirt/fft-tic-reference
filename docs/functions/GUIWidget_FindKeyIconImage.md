# GUIWidget_FindKeyIconImage

- **Address:** `0x1403DB5B4`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `int GUIWidget_FindKeyIconImage(GUIWidget *w, int iconId)`
- **Callers:** not followed
- **Callees:** UITable_GetRowByKey, sub_1403DC8D0, GUIWidget_FindResourceByName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the layout resource of a key icon from its icon id (1100..1265) and returns the resource's id.

## Behavior

- V: ids outside 1100..1265 return 0.
- V: the first call builds a reverse table over UIKeyboardKeyIcon (332) rows 0..166: for each row whose icon_id (+4) lies in 1100..1265 it stores the row key at index icon_id - 1099.
- V: formats the image name of the row key (sub_1403DC8D0), makes a UI name key and returns the resource found by GUIWidget_FindResourceByName (resource +84), or 0.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [sub_1403DC8D0](sub_1403DC8D0.md), [GUIWidget_FindResourceByName](GUIWidget_FindResourceByName.md)

## Referenced by

- Observed behaviours: [PlatformGlyphTextureFiles](../behaviors/PlatformGlyphTextureFiles.md)

## Notes

Name is ours. The stock icon ids lie in this 166-entry window, so it is the inverse of InputGlyph_GetKeyGlyph's last step.

## Open questions

None recorded.
