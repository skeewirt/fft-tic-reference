# NxdDataEnhancedWorldEventRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.enhanced_world_event table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="condition"></a>`0x4` | condition | `int16` | V | Read in the code: Settlement-event condition opcode (0 = row skipped); the other columns are its arguments; run through the 44-entry condition handler table. Observed in the stock rows: 0 to 43, 15 distinct values. |
| <a id="values"></a>`0x8` | values | `int16[] {int32 offset; uint32 count}` | V | Read in the code: The opcode's values (i16 array): opcode 1 compares the variable with element 0; opcode 4 = element 0 is a character number that must be in the party; opcode 43 = element 0 (> 0) is stored as a world map value; every other opcode (25, 26, 30, 31 ...) copies all elements as its arguments (25: event number + a second value; 26: four pairs; 30: three values; 31: event variable number + the next word). Observed in the stock rows: 125 distinct values. |
| <a id="event_var"></a>`0x10` | event_var | `int32` | V | Read in the code: Number of the event variable tested by opcode 1: the entry fails unless EventVar_Read(this) equals the first values element; 0 with opcode 1 makes the whole evaluation return 0. Observed in the stock rows: 0 to 845, 109 distinct values. |
| <a id="town"></a>`0x14` | town | `int32` | V | Read in the code: A town (location) number used by opcodes 32 / 33 (first end of the road to open / close), 34 / 35 (location whose base screen is opened), 36 (location to move to; 255 = the current town) and 42 (the entry fails when that town is already marked); 47 = none, which makes the whole evaluation return 0. Observed in the stock rows: 0 to 47, 44 distinct values. |
| <a id="town_2"></a>`0x18` | town_2 | `int32` | V | Read in the code: The second end of the road opened (opcode 32) or closed (opcode 33) on the world map; 47 = none, which makes the whole evaluation return 0. Observed in the stock rows: 0 to 47, 43 distinct values. |
| <a id="user_situation"></a>`0x1C` | user_situation | `int32` | V | Read in the code: UserSituation key tested by opcode 41: the entry fails unless UserSituation_IsMet(this) is true; 0 with opcode 41 makes the whole evaluation return 0. Observed in the stock rows: 0 to 3240, 12 distinct values. |

## Referenced by

- Described by tables: [NxdDataEnhancedWorldEvent](../tables/NxdDataEnhancedWorldEvent.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
