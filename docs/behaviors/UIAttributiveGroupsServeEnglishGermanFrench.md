# UIAttributiveGroupsServeEnglishGermanFrench

- **Kind:** observed behaviour
- **Scope:** engine (text tags)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [TextTag_ExpandKeyIcon](../functions/TextTag_ExpandKeyIcon.md), [TextTag_CountedNounArticle](../functions/TextTag_CountedNounArticle.md), [TextTag_CountedNounForms](../functions/TextTag_CountedNounForms.md), [TextTag_CountedNounIndexed](../functions/TextTag_CountedNounIndexed.md), [UIAttributive_EnglishForm](../functions/UIAttributive_EnglishForm.md), [UIAttributive_GermanForm](../functions/UIAttributive_GermanForm.md), [UIAttributive_FrenchForm](../functions/UIAttributive_FrenchForm.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UIAttributive table (229) holds three groups of word-form strings, one per language: six English forms, sixteen German and sixteen French; the counted-noun text tags pick the group by the tag name.

## Behavior

- V: TextTag_ExpandKeyIcon compares a tag's name with ennoun, denoun and frnoun: ennoun calls TextTag_CountedNounArticle (UIAttributive_EnglishForm, forms 0..5 = +0x4..+0x18), denoun calls TextTag_CountedNounForms (UIAttributive_GermanForm, forms 0..15 = +0x1C..+0x58, index 4 x case + form) and frnoun calls TextTag_CountedNounIndexed (UIAttributive_FrenchForm, forms 0..15 = +0x5C..+0x98).
- V: each accessor returns the string of the chosen form or an empty string; +0x0 of the row is read by none of the three. In English rows the strings at +0xC and +0x18 (forms 2 and 5) are empty.

## Open questions

None recorded.
