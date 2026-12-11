# SpriteLookAttributeRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One look attribute row.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="frame_kind"></a>`0x0` | frame_kind | `uint8` | V | Frame file kind (0 to 4, 6 or 7 in the stock rows); 5 and up loads that row of the frame file table in load pass 0. |
| <a id="sequence_kind"></a>`0x1` | sequence_kind | `uint8` | V | Animation sequence file kind (0 to 7); 5 and up loads that row of the sequence file table in load pass 1. |
| <a id="pose_remap"></a>`0x2` | pose_remap | `uint8` | V | Pose remap flag (0 or 1): the slot request draws pose 6 as 12 and 7 as 13. |
| <a id="sprite_height"></a>`0x3` | sprite_height | `uint8` | V | The look's sprite height in half units (36 for 167 stock looks, 60, 120 and 0): halved and scaled by the renderer factor at +0x240D0 as a cursor-tile screen offset (BattleCamera_CursorMarginStep), and returned by SceneObject_GetLookHeightBySlot and SceneObject_GetLookHeightByUnitIndex, whose callers compare it with +-12 height steps. |

## Referenced by

- Described by tables: [SpriteLookAttributes](../tables/SpriteLookAttributes.md)

## Open questions

None recorded.
