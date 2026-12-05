# NxdDataEnhancedBattleEventRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.enhanced_battle_event table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="condition"></a>`0x4` | condition | `int16` | V | Read in the code: Trigger-condition opcode of one word of the battle event condition list (0 = row skipped); the other columns are its arguments. Observed in the stock rows: 1 to 39, 17 distinct values. |
| <a id="unknown06"></a>`0x6` | unknown06 | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="chara_control_id"></a>`0x8` | chara_control_id | `int16` | M | Measured over every stock row: Every value is a key of nxd.CharaControlId. Observed in the stock rows: 0 to 1006, 56 distinct values. |
| <a id="unknown0a"></a>`0xA` | unknown0a | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="event_var"></a>`0xC` | event_var | `int16` | V | Read in the code: Number of the event variable tested by opcode 1: the condition holds when SceneVar_Read(this) equals the first element of the values array (+0x14). Observed in the stock rows: 0 to 509, 22 distinct values. |
| <a id="unknown0e"></a>`0xE` | unknown0e | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="event_id"></a>`0x10` | event_id | `int16` | V | Read in the code: The event number started by opcodes 25 and 28: the evaluator writes it to scene variable 39 (current event) and reports the chain as fired; opcode 28 also sets GlobalWork +108 = 1. Observed in the stock rows: 0 to 886, 390 distinct values. |
| <a id="unknown12"></a>`0x12` | unknown12 | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="values"></a>`0x14` | values | `int16[] {int32 offset; uint32 count}` | V | Read in the code: The opcode's trailing values (i16 array: offset dword +0x14, count dword +0x18): opcode 1 compares the variable with element 0; opcodes 5..8 use element 0 as the HP (5/6) or HP-percent (7/8) threshold; opcodes 24 and 37 use elements 0, 1, 2 as tile x, tile y and height layer (only when the count is exactly 3). Observed in the stock rows: 65 distinct values. |
| <a id="guide"></a>`0x1C` | guide | `int16` | V | Read in the code: Guide key shown by opcode 30: the evaluator calls Guide_TryAutoShow with it and reports the chain as fired. Observed in the stock rows: 0 in every row. |
| <a id="unknown1e"></a>`0x1E` | unknown1e | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="situation_flag"></a>`0x20` | situation_flag | `int16` | V | Read in the code: Index of a flag byte of the situation store tested by opcodes 31 (flag set) and 32 (flag clear): byte g_UserSituation +72 + n (or +152 + n when the store's bank bit +16 & 1 is set). Observed in the stock rows: 0 to 14, 4 distinct values. |
| <a id="unknown24"></a>`0x24` | unknown24 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |

## Referenced by

- Described by tables: [NxdDataEnhancedBattleEvent](../tables/NxdDataEnhancedBattleEvent.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
