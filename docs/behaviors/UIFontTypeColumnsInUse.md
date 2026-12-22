# UIFontTypeColumnsInUse

- **Kind:** observed behaviour
- **Scope:** engine (UIFontType table 27)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GUIFontSlots_LoadUsedFonts](../functions/GUIFontSlots_LoadUsedFonts.md), [GUITextNode_Draw](../functions/GUITextNode_Draw.md), [GUITextNode_Layout](../functions/GUITextNode_Layout.md), [GUITextNode_HandleTag](../functions/GUITextNode_HandleTag.md), [GUITextNode_FinishLine](../functions/GUITextNode_FinishLine.md), [GUIFontTable](../structs/GUIFontTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which UIFontType columns the text code reads and what for.

## Behavior

- V: path (+0x4): read only by GUIFontSlots_LoadUsedFonts (opens the font resource).
- V: baseline (+0x8): the pen y of a glyph is the line y + baseline / 64 x size x glyph scale (GUITextNode_Draw, GUITextNode_FinishLine).
- V: glyph_scale (+0xC): the glyph scale of GUITextNode_Layout (0x1403DD149) and of the text tag 0xE100 in GUITextNode_HandleTag (0x1403DD72F); glyph_scale_2 (+0x10) the same when the font table's flag byte is set.
- V: letter_spacing (+0x14): times the size, stored as the layout state's spacing (+56).
- V: the column at +0x0 is not read.
- V (data): the stock table has 19 rows; 3, 4, 8, 9 and 18 have no path. Row 18 lies past the 18 types the text code draws.
- V (seen live 2026-12-22): a path given to an empty row (tried with one, row 3) loads and draws like a stock font once a UIFontSet row names it; every text of a UIFontSet row that names type 30 was blank.

## Open questions

? whether the font table's flag byte is ever set.
