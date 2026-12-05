# SceneUnit_DrawExtraCopies

- **Address:** `0x140266768`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_DrawExtraCopies(SceneUnitSlot *scene)`
- **Callers:** SceneUnit_Draw
- **Callees:** SceneUnit_DrawList, sub_140274D20

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws six extra copies of a scene unit's sprite from the points stored at unit +900.

## Behavior

- V: six SceneUnit_DrawList calls, one per point at unit +900, with the draw flags (+0x18 ^ +341) & 0xFF9E | 1: semi-transparent, no shading, page bits 5 and 6 cleared.
- I: an after-image effect.

## State touched

- Calls: [SceneUnit_DrawList](SceneUnit_DrawList.md)

## Notes

Name is ours.

## Open questions

None recorded.
