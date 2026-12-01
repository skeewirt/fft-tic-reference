# MoveProgram_Fall

- **Address:** `0x140317DD8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_Fall(void *scene)`
- **Callers:** sub_14026CAA4 (through g_SceneMovePrograms[13])
- **Callees:** SceneUnit_StartAfterimage, SceneObject_FindByUnitIndex, sub_140262AF4, sub_140262B20, sub_140262CAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Movement program 13: drops a unit's sprite straight down onto the ground under it, speeding up as it falls.

## Behavior

- V: state 0 starts the afterimage trail and a fall speed of g_SceneGravity; +0x318 = 0.
- V: in battle state 52 it clears the target count (+0x1A9) and writes the centre of the unit's own tile: x into +0x4C / +0x24, and the z value into the word +0x50 and the height dword +0x28 (as the code reads), then takes the ground under the unit.
- V: the ground is the first target's tile when the action has targets, else the tile of the unit's action request (its height through sub_140262AF4 / sub_140262B20; for a scene unit whose +0x12C & 3 is 1 the height is raised by a word of the object sub_140262AF4 returns, minus 10).
- V: each frame: height += speed, speed += g_SceneGravity, until the height reaches the ground; then it sets the height to the ground, stops the trail and ends the program.
- V (seen live 2026-11-30, a Jump to the empty tile (9, 12): from (9, 15)): the height went from -310 to -8 in 32 frames, each step longer than the last (1, 1, 2, 2, 3, 3, 4 ... 18), then was set to the ground there (-12).

## State touched

- Calls: [SceneUnit_StartAfterimage](SceneUnit_StartAfterimage.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140317DD8.

## Open questions

None recorded.
