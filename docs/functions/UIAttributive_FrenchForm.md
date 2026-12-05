# UIAttributive_FrenchForm

- **Address:** `0x1400F4430`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *UIAttributive_FrenchForm(int row, int form)`
- **Callers:** TextTag_CountedNounIndexed
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns one French word form of a UIAttributive row, or an empty string.

## Behavior

- V: fetches the row (table 229) and switches on the form: forms 0..15 are the strings at +0x5C..+0x98 (columns french_form_0..15); any other form gives an empty string.
- V: TextTag_CountedNounIndexed passes 4 x (byte +24 + 2 x byte +26) + form; TextTag_ExpandKeyIcon calls it for the tag 'frnoun'.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [TextTag_CountedNounIndexed](TextTag_CountedNounIndexed.md)
- Observed behaviours: [UIAttributiveGroupsServeEnglishGermanFrench](../behaviors/UIAttributiveGroupsServeEnglishGermanFrench.md)

## Notes

Name is ours (was sub_1400F4430). Serves French. The column offsets (form 15 is +0x98) are reached through the switch on the form, not as literal operands.

## Open questions

None recorded.
