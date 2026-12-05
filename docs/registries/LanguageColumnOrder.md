# LanguageColumnOrder

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [Language_ColumnIndex](../functions/Language_ColumnIndex.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The order of per-language values in table rows that hold seven of them, and the language code that selects each. The index comes from Language_ColumnIndex.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="japanese"></a>0 | `Japanese` |  | V | Language code 0 -> index 0 (the default element). |
| <a id="english"></a>1 | `English` |  | V | Language code 1 -> index 1. |
| <a id="german"></a>2 | `German` |  | V | Language code 3 -> index 2. |
| <a id="french"></a>3 | `French` |  | V | Language code 2 -> index 3. |
| <a id="simplifiedchinese"></a>4 | `SimplifiedChinese` |  | V | Language code 4 -> index 4. |
| <a id="traditionalchinese"></a>5 | `TraditionalChinese` |  | V | Language code 5 -> index 5. |
| <a id="korean"></a>6 | `Korean` |  | V | Language code 6 -> index 6. |

## Behavior

- V: a missing language information record gives index 1.

## Referenced by

- Observed behaviours: [PerLanguageValueArrays](../behaviors/PerLanguageValueArrays.md)

## Notes

The ids here are the array indexes. The language codes are those of the game's language information record.

## Open questions

None recorded.
