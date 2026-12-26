# UnitTagBlock

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 1000 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The parts of one unit's tag on the field (name, HP bar, status icon, KO count, balloon). The battle's main window has 21 of them at +0x110, by battle slot.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="part"></a>`0x0` | part | `void *` | V | The layout part `FieldUnitNN`. |
| <a id="component"></a>`0x8` | component | `void *` | V | Its component; one state of it is the unit's light. |
| <a id="text_1"></a>`0x48` | text_1 | `UIGadgetText` | V | First of six text objects. |
| <a id="text_2"></a>`0xB0` | text_2 | `UIGadgetText` | V | Second text object. |
| <a id="text_3"></a>`0x180` | text_3 | `UIGadgetText` | V | Third text object. |
| <a id="text_4"></a>`0x1E8` | text_4 | `UIGadgetText` | V | Fourth text object. |
| <a id="text_5"></a>`0x2B8` | text_5 | `UIGadgetText` | V | Fifth text object. |
| <a id="text_6"></a>`0x320` | text_6 | `UIGadgetText` | V | Sixth text object. |
| <a id="hp_share_shown"></a>`0x3D8` | hp_share_shown | `float` | V | The share of HP the bar shows; -1 none yet. |
| <a id="hp_share_aimed_at"></a>`0x3DC` | hp_share_aimed_at | `float` | V | The share the bar runs to. |
| <a id="hp_state_shown"></a>`0x3E0` | hp_state_shown | `int32` | V | Which of the three bars is shown; -1 none yet. |
| <a id="draw_all"></a>`0x3E4` | draw_all | `uint8` | V | Not 0: every part is filled anew. |
| <a id="hidden"></a>`0x3E5` | hidden | `uint8` | V | Not 0: the tag is hidden. |

## Behavior

- V: the parts are bound once when the window is made (UnitTag_BindParts a unit) and emptied by UnitTags_ResetAll; sub_14010C624 fills one unit's parts from its UnitTagEntry.

## Referenced by

- Written by: [UnitTag_BindParts](../functions/UnitTag_BindParts.md)

## Open questions

None recorded.
