# LoreDictionary_GetAffiliationIdByPair

- **Address:** `0x1401E5DE8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int LoreDictionary_GetAffiliationIdByPair(int pair)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the affiliation id of the glossary row that a table 283 pair names.

## Behavior

- V: LoreAffiliation icon (+0x8) through the pair; GlossaryCharacterPage_Fill draws it at +1048 (node +272) and plays 'Show', or 'Hide' when it is 0.

## Open questions

None recorded.
