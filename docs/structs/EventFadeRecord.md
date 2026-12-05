# EventFadeRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The record EventFade_ApplyToUnitGroup takes: which unit group to fade and how.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="group_id"></a>`0x0` | group_id | `uint16` | V | The scene group or unit id (SceneGroup_ResolveId); a single unit stops the loop after the first. |
| <a id="mode"></a>`0x2` | mode | `uint8` | V | The fade mode passed to ClutFade_UnitSlot (0 fades by the change, 4 fades back). |
| <a id="red"></a>`0x3` | red | `int8` | V | The change on the red channel (-31 at deployment). |
| <a id="green"></a>`0x4` | green | `int8` | V | The change on the green channel. |
| <a id="blue"></a>`0x5` | blue | `int8` | V | The change on the blue channel. |
| <a id="duration"></a>`0x6` | duration | `uint8` | I | The fade duration; its width was not recorded. |

## Behavior

- V: sub_140210AF0 (state 83) and Deployment_Finish (state 84) build the record for the units of g_DeploymentDimmedUnitIds.

## Notes

Size 8 is inferred from the listed fields.

## Open questions

? the duration's width.
