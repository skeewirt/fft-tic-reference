# UIAttributive_EnglishForm

- **Address:** `0x1400F3F10`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *UIAttributive_EnglishForm(int row, int form)`
- **Callers:** TextTag_CountedNounArticle
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns one English word form of a UIAttributive row, or an empty string.

## Behavior

- V: fetches the row (table 229) and switches on the form: forms 0..5 are the strings at +0x4, +0x8, +0xC, +0x10, +0x14 and +0x18 (columns english_form_0..5); any other form gives an empty string.
- V: +0x0 of the row is not read.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [TextTag_CountedNounArticle](TextTag_CountedNounArticle.md)
- Observed behaviours: [UIAttributiveGroupsServeEnglishGermanFrench](../behaviors/UIAttributiveGroupsServeEnglishGermanFrench.md)

## Notes

Name is ours (was sub_1400F3F10). The column offsets are reached through the switch on the form (the last case, form 5, is +0x18; the body computes them from the form, so the offset is not a literal operand there). TextTag_ExpandKeyIcon calls TextTag_CountedNounArticle for the tag 'ennoun', so this group of columns serves English.

## Open questions

None recorded.
