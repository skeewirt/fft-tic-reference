# GUIFontSlots_LoadUsedFonts

- **Address:** `0x1403DB894`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GUIFontSlots_LoadUsedFonts(GUIFontSlots *slots, int language)`
- **Callers:** not recorded
- **Callees:** sub_1403DBBBC, UITable_GetRow, Resource_FindOrOpen, sub_140095E88

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the font resource of every font type that some UIFontSet row uses for the given language and releases the rest.

## Behavior

- V: marks which of the 18 font types any UIFontSet row (table 21) uses for the language: the row's first font type (+0x4 of the record) for Japanese and the default, the byte at +0x38 for languages 1..3, the bytes at +0x48 / +0x4C / +0x50 for 4 / 5 / 6.
- V: for each marked type whose UIFontType row (table 27) has a non-empty path (+0x4), the font resource is opened (Resource_FindOrOpen) into slot +136 + 16 x type; unmarked types are released.
- V: slot byte +8 = the running index of the loaded font (or -1), byte +9 = 0.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md), [Resource_FindOrOpen](Resource_FindOrOpen.md)
- Reads: [UIFontSetRuntimeRow](../structs/UIFontSetRuntimeRow.md), [g_GUIFontTable](../globals/g_GUIFontTable.md)

## Referenced by

- Observed behaviours: [UIFontTypeColumnsInUse](../behaviors/UIFontTypeColumnsInUse.md)

## Notes

Reads UIFontSet +0x4 / +0x38 / +0x48 / +0x4C / +0x50 and UIFontType +0x4; writes the 18 font slots.

## Open questions

None recorded.
