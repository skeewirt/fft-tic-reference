# NxdDataWorldSituationBalloonRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 76 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.world_situation_balloon table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="element"></a>`0x8` | element | `string (int32 offset)` | M | Measured over every stock row: The name of the interface element. Observed in the stock rows: 90 distinct values, 1 empty. |
| <a id="tail_corner"></a>`0xC` | tail_corner | `int32` | V | Read in the code: Which corner the balloon's tail points to: 1 plays state 'RT', 2 'RB', 3 'LT', 4 'LB' on the element node; any other value plays 'TL%02dTailPos' (the current period's own tail state). This is the value for the Japanese column and the fallback for every language whose own column is 0. Observed in the stock rows: 0 to 4, 5 distinct values. |
| <a id="tail_corner_en"></a>`0x10` | tail_corner_en | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in English (language code 1, also used when g_LanguageInfo is null); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="tail_corner_de"></a>`0x14` | tail_corner_de | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in German (language code 3); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="tail_corner_fr"></a>`0x18` | tail_corner_fr | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in French (language code 2); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="tail_corner_cs"></a>`0x1C` | tail_corner_cs | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in Simplified Chinese (code 4); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="tail_corner_ct"></a>`0x20` | tail_corner_ct | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in Traditional Chinese (code 5); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="tail_corner_ko"></a>`0x24` | tail_corner_ko | `int32` | V | Read in the code: The tail corner (as tail_corner) used when the game runs in Korean (code 6); 0 = use tail_corner. Observed in the stock rows: 0 in every row. |
| <a id="offset_x"></a>`0x28` | offset_x | `int32` | V | Read in the code: Horizontal offset added to the balloon node's own position (Japanese column, and the fallback for any language whose own column is 0). Observed in the stock rows: -266 to 189, 42 distinct values. |
| <a id="offset_x_en"></a>`0x2C` | offset_x_en | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in English (language code 1, also used when g_LanguageInfo is null); 0 = use offset_x. Observed in the stock rows: 0 in every row. |
| <a id="offset_x_de"></a>`0x30` | offset_x_de | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in German (language code 3); 0 = use offset_x. Observed in the stock rows: 0 in every row. |
| <a id="offset_x_fr"></a>`0x34` | offset_x_fr | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in French (language code 2); 0 = use offset_x. Observed in the stock rows: 0 to 13, 3 distinct values. |
| <a id="offset_x_cs"></a>`0x38` | offset_x_cs | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in Simplified Chinese (code 4); 0 = use offset_x. Observed in the stock rows: 0 in every row. |
| <a id="offset_x_ct"></a>`0x3C` | offset_x_ct | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in Traditional Chinese (code 5); 0 = use offset_x. |
| <a id="offset_x_ko"></a>`0x40` | offset_x_ko | `int32` | V | Read in the code: Horizontal offset of the balloon (as offset_x) when the game runs in Korean (code 6); 0 = use offset_x. |
| <a id="offset_y"></a>`0x44` | offset_y | `int32` | V | Read in the code: Vertical offset added to the balloon node's own position (Japanese column, and the fallback for any language whose own column is 0). |
| <a id="offset_y_en"></a>`0x48` | offset_y_en | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in English (language code 1, also when g_LanguageInfo is null); 0 = use offset_y. |
| <a id="offset_y_de"></a>`0x4C` | offset_y_de | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in German (code 3); 0 = use offset_y. |
| <a id="offset_y_fr"></a>`0x50` | offset_y_fr | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in French (code 2); 0 = use offset_y. |
| <a id="offset_y_cs"></a>`0x54` | offset_y_cs | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in Simplified Chinese (code 4); 0 = use offset_y. |
| <a id="offset_y_ct"></a>`0x58` | offset_y_ct | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in Traditional Chinese (code 5); 0 = use offset_y. |
| <a id="offset_y_ko"></a>`0x5C` | offset_y_ko | `int32` | V | Read in the code: Vertical offset of the balloon (as offset_y) when the game runs in Korean (code 6); 0 = use offset_y. |
| <a id="scale_frame"></a>`0x60` | scale_frame | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts (default slot); the state is played only when the frame is 0 or more (-1 = not played). |
| <a id="scale_frame_en"></a>`0x62` | scale_frame_en | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in English (language code 1, also when no language is set); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="scale_frame_de"></a>`0x64` | scale_frame_de | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in German (code 3); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="scale_frame_fr"></a>`0x66` | scale_frame_fr | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in French (code 2); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="scale_frame_cs"></a>`0x68` | scale_frame_cs | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in Simplified Chinese (code 4); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="scale_frame_ct"></a>`0x6A` | scale_frame_ct | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in Traditional Chinese (code 5); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="scale_frame_ko"></a>`0x6C` | scale_frame_ko | `int16` | V | Read in the code: Frame at which the balloon's 'Scale' state starts when the game runs in Korean (code 6); the state is played only when the frame is 0 or more (-1 = not played, use scale_frame). |
| <a id="turn_frame"></a>`0x6E` | turn_frame | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts (default slot); played only when 0 or more (-1 = not played). |
| <a id="turn_frame_en"></a>`0x70` | turn_frame_en | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in English (language code 1, also when no language is set); played only when 0 or more (-1 = not played, use turn_frame). |
| <a id="turn_frame_de"></a>`0x72` | turn_frame_de | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in German (code 3); played only when 0 or more (-1 = not played, use turn_frame). |
| <a id="turn_frame_fr"></a>`0x74` | turn_frame_fr | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in French (code 2); played only when 0 or more (-1 = not played, use turn_frame). |
| <a id="turn_frame_cs"></a>`0x76` | turn_frame_cs | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in Simplified Chinese (code 4); played only when 0 or more (-1 = not played, use turn_frame). |
| <a id="turn_frame_ct"></a>`0x78` | turn_frame_ct | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in Traditional Chinese (code 5); played only when 0 or more (-1 = not played, use turn_frame). |
| <a id="turn_frame_ko"></a>`0x7A` | turn_frame_ko | `int16` | V | Read in the code: Frame at which the balloon's 'Turn' state starts when the game runs in Korean (code 6); played only when 0 or more (-1 = not played, use turn_frame). |

## Referenced by

- Described by tables: [NxdDataWorldSituationBalloon](../tables/NxdDataWorldSituationBalloon.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
