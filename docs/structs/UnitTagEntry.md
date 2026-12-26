# UnitTagEntry

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 448 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What one unit's tag is to show. The battle's main window has 21 at +0x9590 and the 21 of the frame before at +0xBA50, so that only what changed is drawn again.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="argument_0"></a>`0x0` | argument_0 | `int32` | V | First argument of TurnPanel_FillUnitEntry. |
| <a id="argument_1"></a>`0x4` | argument_1 | `int32` | V | Second argument. |
| <a id="look"></a>`0x8` | look | `int32` | V | The unit's look; -1 none. |
| <a id="hp"></a>`0x10` | hp | `int32` | V | HP. |
| <a id="max_hp"></a>`0x14` | max_hp | `int32` | V | Highest HP. |
| <a id="ko_count"></a>`0x18` | ko_count | `int32` | V | The KO count; -1 none, 255 hides the tag. |
| <a id="hp_bar"></a>`0x20` | hp_bar | `int32` | V | Which of the three HP bars. |
| <a id="flags"></a>`0x30` | flags | `uint32` | V | Flags. |
| <a id="status_icon_count"></a>`0x34` | status_icon_count | `uint32` | V | Number of status icons. |
| <a id="status_icons"></a>`0x38` | status_icons | `uint8[40]` | V | The status icons. |
| <a id="name"></a>`0x60` | name | `char[64]` | V | The name. |
| <a id="balloon"></a>`0xA0` | balloon | `char[264]` | V | The balloon's text. |
| <a id="statuses"></a>`0x1A8` | statuses | `uint8[5]` | V | The unit's status bytes. |
| <a id="status_timers"></a>`0x1AD` | status_timers | `uint8[16]` | V | The statuses' timers. |
| <a id="hidden"></a>`0x1BD` | hidden | `uint8` | V | Not 0: the tag is hidden. |

## Behavior

- V: TurnPanel_FillUnitEntry writes it and answers 1 while the HP share shown has not reached the new one; TurnPanel_RefreshUnit then keeps the unit marked and fills it again on the next frame.

## Referenced by

- Written by: [TurnPanel_FillUnitEntry](../functions/TurnPanel_FillUnitEntry.md), [UnitTags_ResetAll](../functions/UnitTags_ResetAll.md)

## Open questions

None recorded.
