# Scene_ProjectPoint

- **Address:** `0x1400D31CC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int64_t Scene_ProjectPoint(void *view, int32_t *out, const int16_t *point)`
- **Callers:** Deployment_StepState, sub_1401F3F70, BattleCamera_FollowStep, sub_14024C7F8 (3 sites), UnitSprite_DepthSort, CursorTile_ProjectToScreen (2 sites), sub_1402707A8, EffectCb_TubeMesh8x8 (3 sites), EffectSprite_StepAnimation (2 sites)
- **Callees:** sub_1400D6044, Matrix_PlacePoint, sub_1400D421C, sub_1400D40E0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out where a point of the battlefield lies on the screen.

## Behavior

- V: with the free camera (0x142E7FC98 not 0 and 0x142E7FAFC 1) the point is put through the 4 x 4 matrix at 0x1407DC648: x plus the words 0x1411A3780 and 0x143540100, times the float 0x142E7FAF0; y plus the words 0x1411A3782 and 0x143540102, times 0x142E7FAF4; z times 0x142E7FAF0. The result is turned into the units of a picture of 374 x 240.
- V: sub_140210AF0 writes that matrix on each frame (0x1402113A3) before it carries out the battle state and draws the units; sub_14025650C copies it into the renderer (+840) for the frame's draw list.
- V: without the free camera it goes through Matrix_PlacePoint when 0x142E8003C is not 0, else through sub_1400D421C and sub_1400D40E0.

## State touched

- Calls: [Matrix_PlacePoint](Matrix_PlacePoint.md)

## Notes

Name is ours. Source: exe code read 2026-12-26. 658 bytes, read whole.

## Open questions

None recorded.
