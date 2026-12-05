# StatusScreenSkinFields

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The fields of the status screen object that the skin list and the unit summary use (the object is large; only these were read).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="summary"></a>`0x1C60` | summary | `UnitSummaryRecord` | V | The unit summary (+7264..+7363). |
| <a id="chara_color_skin"></a>`0x1C64` | chara_color_skin | `int32` | V | Inside the summary: the Chara row's chara_color_skin. |
| <a id="base_stats"></a>`0x1C74` | base_stats | `uint32[15]` | V | The screen's base stat dwords (a1[1821..1835]) that the deltas are added to. |
| <a id="screen_mode"></a>`0x1CB4` | screen_mode | `int32` | V | The screen mode (0 = the plain status view; the skin list is built only then). |
| <a id="skin_list"></a>`0x2200` | skin_list | `uint16[4]` | V | The skin choices offered (-1 = none): a CharaColorSkin row number n. |
| <a id="skin_index"></a>`0x2208` | skin_index | `int32` | V | The current skin index; action 0x8A advances it ((index + 1) % 4, wrapping to 0 on an empty entry). |

## Behavior

- V: StatusScreen_BuildSkinList fills +8704.. and +8712; StatusScreen_HandleInput cycles +8712 and sends UI event 139.

## Notes

Offsets are decimal.

## Open questions

None recorded.
