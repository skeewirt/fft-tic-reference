# NxdDataAbilityReactionVoiceTypeRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 48 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ability_reaction_voice_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="voice_rule_0"></a>`0x4` | voice_rule_0 | `int32` | V | Read in the code: The allow/deny policy for question 0 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 to 4, 3 distinct values. |
| <a id="voice_rule_1"></a>`0x8` | voice_rule_1 | `int32` | V | Read in the code: The allow/deny policy for question 1 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 to 4, 3 distinct values. |
| <a id="voice_rule_2"></a>`0xC` | voice_rule_2 | `int32` | V | Read in the code: The allow/deny policy for question 2 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="voice_rule_3"></a>`0x10` | voice_rule_3 | `int32` | V | Read in the code: The allow/deny policy for question 3 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="voice_rule_4"></a>`0x14` | voice_rule_4 | `int32` | V | Read in the code: The allow/deny policy for question 4 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 1 to 4, 2 distinct values. |
| <a id="voice_rule_5"></a>`0x18` | voice_rule_5 | `int32` | V | Read in the code: The allow/deny policy for question 5 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 in every row. |
| <a id="voice_rule_6"></a>`0x1C` | voice_rule_6 | `int32` | V | Read in the code: The allow/deny policy for question 6 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 0 in every row. |
| <a id="voice_rule_7"></a>`0x20` | voice_rule_7 | `int32` | V | Read in the code: The allow/deny policy for question 7 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 1 to 4, 2 distinct values. |
| <a id="voice_rule_8"></a>`0x24` | voice_rule_8 | `int32` | V | Read in the code: The allow/deny policy for question 8 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 1 to 4, 2 distinct values. |
| <a id="voice_rule_9"></a>`0x28` | voice_rule_9 | `int32` | V | Read in the code: The allow/deny policy for question 9 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 1 in every row. |
| <a id="voice_rule_10"></a>`0x2C` | voice_rule_10 | `int32` | V | Read in the code: The allow/deny policy for question 10 of the ability's rule row: 0 allow, 1 deny, 2 allow when sub_14026A508(unit) holds, 3 deny when it holds, 4 allow only the first time per unit, any other value allow. Observed in the stock rows: 1 in every row. |

## Referenced by

- Described by tables: [NxdDataAbilityReactionVoiceType](../tables/NxdDataAbilityReactionVoiceType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
