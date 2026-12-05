# UIAttributive_GermanForm

- **Address:** `0x1400F40D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *UIAttributive_GermanForm(int row, int form)`
- **Callers:** TextTag_CountedNounForms
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns one German word form of a UIAttributive row, or an empty string.

## Behavior

- V: fetches the row (table 229) and switches on the form: forms 0..15 are the strings at +0x1C..+0x58 (columns german_form_0..15); any other form gives an empty string.
- V: TextTag_CountedNounForms passes 4 x case + form; TextTag_ExpandKeyIcon calls it for the tag 'denoun'.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [TextTag_CountedNounForms](TextTag_CountedNounForms.md)
- Observed behaviours: [UIAttributiveGroupsServeEnglishGermanFrench](../behaviors/UIAttributiveGroupsServeEnglishGermanFrench.md)

## Notes

Name is ours (was sub_1400F40D8). Serves German. The column offsets (form 15 is +0x58) are reached through the switch on the form, not as literal operands.

## Open questions

None recorded.
