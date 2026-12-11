# NxdDataMessageWindowAnimationTypeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.message_window_animation_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="show_state_name"></a>`0x4` | show_state_name | `string (int32 offset)` | V | Read in the code: String offset of a UI state name that shows the message window; the state is stopped when the window switches to the other animation and is played after the window-show wait. Observed in the stock rows: 7 distinct values, 0 empty. |
| <a id="hide_state_name"></a>`0x8` | hide_state_name | `string (int32 offset)` | V | Read in the code: String offset of the second UI state name; it is the one played while the window is being hidden and the one whose finished flag ends the show wait. Observed in the stock rows: 7 distinct values, 0 empty. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="duration"></a>`0x10` | duration | `float32` | V | Read in the code: A time in seconds; the reader multiplies it by 60 and the balloon waits that many frames while the hiding state plays. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="speed"></a>`0x14` | speed | `float32` | V | Read in the code: Float written to field +72 of every node of the window's 'Talk_B' state list when the message window starts its talking animation; 1.0 is the value used when the row or table is missing. Observed in the stock rows: 0.3 to 1, 2 distinct values. |
| <a id="animate"></a>`0x18` | animate | `uint8` | V | Read in the code: When non-zero, a message-window state switch stops one of the two named states and plays the other; when zero the switch function does nothing. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="force_draw"></a>`0x19` | force_draw | `uint8` | V | Read in the code: A boolean that makes the message-balloon loop flush the pending render commands before its next text step, the same effect the fast-forward flag has. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown1a"></a>`0x1A` | unknown1a | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown1b"></a>`0x1B` | unknown1b | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataMessageWindowAnimationType](../tables/NxdDataMessageWindowAnimationType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
