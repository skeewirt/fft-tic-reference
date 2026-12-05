# PerLanguageValueArrays

- **Kind:** observed behaviour
- **Scope:** engine (WorldSituationBalloon)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [Language_ColumnIndex](../functions/Language_ColumnIndex.md), [WorldSituationBalloon_Layout](../functions/WorldSituationBalloon_Layout.md), [LanguageColumnOrder](../registries/LanguageColumnOrder.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Rows that hold seven per-language values store them in the order of the registry LanguageColumnOrder; element 0 is the default.

## Behavior

- V: a WorldSituationBalloon row is 124 bytes: +0x0 dword, +0x4 string, +0x8 string (the element's name), +0xC dword[7] tail corner, +0x28 dword[7] x offset, +0x44 dword[7] y offset, +0x60 word[7] 'Scale' start frame, +0x6E word[7] 'Turn' start frame.
- V: the reader uses the value at the language's index, falling back to element 0 when the language's own element is 0 (or -1 for frames).
- V: stock: Balloon001 has Scale frame 7 and Turn frame 312 in element 0, -1 elsewhere.

## Open questions

None recorded.
