# NxdDataEventCharaDrawRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.event_chara_draw table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="chara_control_id"></a>`0x4` | chara_control_id | `int32` | M | Measured over every stock row: Every value is a key of nxd.CharaControlId. Observed in the stock rows: 2 to 508, 14 distinct values. |
| <a id="x_min"></a>`0x8` | x_min | `int16` | V | Read in the code: Lowest x (map units, 28 per tile) of the box inside which the character's sprite gets the depth bias: UnitSprite_DepthSort adds +0x10 to the sprite's depth key only when the sprite's position (x = position word 0, y = position word 2, the axis of tile y) lies within x_min..x_max and y_min..y_max. Observed in the stock rows: 0 in every row. |
| <a id="x_max"></a>`0xA` | x_max | `int16` | V | Read in the code: Highest x (map units, 28 per tile) of the box inside which the character's sprite gets the depth bias: UnitSprite_DepthSort adds +0x10 to the sprite's depth key only when the sprite's position (x = position word 0, y = position word 2, the axis of tile y) lies within x_min..x_max and y_min..y_max. Observed in the stock rows: -1 in every row. |
| <a id="y_min"></a>`0xC` | y_min | `int16` | V | Read in the code: Lowest y (map units, 28 per tile) of the box inside which the character's sprite gets the depth bias: UnitSprite_DepthSort adds +0x10 to the sprite's depth key only when the sprite's position (x = position word 0, y = position word 2, the axis of tile y) lies within x_min..x_max and y_min..y_max. Observed in the stock rows: 0 in every row. |
| <a id="y_max"></a>`0xE` | y_max | `int16` | V | Read in the code: Highest y (map units, 28 per tile) of the box inside which the character's sprite gets the depth bias: UnitSprite_DepthSort adds +0x10 to the sprite's depth key only when the sprite's position (x = position word 0, y = position word 2, the axis of tile y) lies within x_min..x_max and y_min..y_max. Observed in the stock rows: -1 in every row. |
| <a id="depth_bias"></a>`0x10` | depth_bias | `int16` | V | Read in the code: Amount added to the character's sprite depth key (scene object +0x138) by UnitSprite_DepthSort while the sprite is inside the box +0x8..+0xE; 0 = no adjustment. Applies to rows of the event currently loaded (the table key is the event number) while the battle state is 52, 58 or 59. Observed in the stock rows: -8 to 2, 7 distinct values. |
| <a id="unknown12"></a>`0x12` | unknown12 | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataEventCharaDraw](../tables/NxdDataEventCharaDraw.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
