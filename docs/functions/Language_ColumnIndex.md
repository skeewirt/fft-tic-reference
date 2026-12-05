# Language_ColumnIndex

- **Address:** `0x140179C5C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int Language_ColumnIndex(void)`
- **Callers:** WorldSituationBalloon_Layout
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Maps the game's language code to the index of the per-language value in a table row that stores seven values.

## Behavior

- V: the language code is read from g_LanguageInfo +8: 0 (Ja) -> 0, 1 (En) -> 1, 2 (Fr) -> 3, 3 (De) -> 2, 4 (Cs) -> 4, 5 (Ct) -> 5, 6 (Ko) -> 6; a null g_LanguageInfo gives 1.
- I: per-language arrays are therefore stored in the order ja, en, de, fr, cs, ct, ko (the mapping swaps the codes of French and German).

## Referenced by

- Called by: [WorldSituationBalloon_Layout](WorldSituationBalloon_Layout.md)
- Observed behaviours: [PerLanguageValueArrays](../behaviors/PerLanguageValueArrays.md)
- Resolves registries: [LanguageColumnOrder](../registries/LanguageColumnOrder.md)

## Open questions

None recorded.
