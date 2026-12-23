# MoveProgram_ToTarget

- **Address:** `0x1403175C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_ToTarget(void *scene, int withHeight)`
- **Callers:** sub_14031790C, sub_14031793C
- **Callees:** SceneObject_FindByUnitIndex, sub_140262808

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Movement programs 4 and 8: carries a unit's sprite in a straight line to its action's target over the program's frame count (8 keeps its height).

## Behavior

- V: state 0 works out the distance to cover: in battle state 52 the centre of the unit's own tile; else, when the action has targets (the scene unit's +0x1A9 count and +0x1AA list), the first target's fixed-point position; else the centre of the tile in the unit's action request (unit +0x1AC x, +0x1AE layer, +0x1B0 y) with that tile's height (sub_140262808). Velocity = distance / frame count (+0x98).
- V: each frame adds the velocity to x and z, and to the height only when withHeight is non-zero, until the count runs out; then the program ends (+0x93 = 0).
- V: program 4 is MoveProgram_ToTarget(scene, 1), program 8 is MoveProgram_ToTarget(scene, 0) (the wrappers sub_14031790C and sub_14031793C).
- V (seen live 2026-11-30, a Jump to the empty tile (9, 12): from (9, 15)): program 8 with a count of 1 put the airborne sprite over the target at once: z 434 -> 350 (tile 15 -> 12) in one frame, height kept at -310.

## State touched

- Calls: [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [sub_140262808](sub_140262808.md)

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_1403175C0. The target scene object's fixed-point position is read at its +0x24 / +0x28 / +0x2C.

## Open questions

None recorded.
