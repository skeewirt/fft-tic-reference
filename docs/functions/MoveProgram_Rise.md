# MoveProgram_Rise

- **Address:** `0x140317CDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_Rise(void *scene)`
- **Callers:** sub_14026CAA4 (through g_SceneMovePrograms[12])
- **Callees:** sub_140262CAC, Fixed_Sqrt, SceneUnit_StartAfterimage, BattleAnim_StartMotion

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Movement program 12: lifts a unit's sprite straight up off the screen, as a Jump takes off.

## Behavior

- V: state 0: launch speed = Fixed_Sqrt(2 x g_SceneGravity x (288 - the unit's ground height, sub_140262CAC)), upward; frame count = that speed / g_SceneGravity; starts the afterimage trail (SceneUnit_StartAfterimage) and sets bit 0x200 of the flag dword +0x160 (bts bit 9; MoveProgram_HopHome clears it).
- V: each frame: height += velocity, velocity += g_SceneGravity (the climb slows), until the count runs out; then it stops the trail (+0x380 = 0), sets +0x318 = 1, ends the program (+0x93 = 0) and starts motion 2.
- V: copies the fixed-point position to the words +0x4C..+0x50 every frame.
- V (seen live 2026-11-30, a Jump to the empty tile (9, 12): from (9, 15)): the height word went from -6 to -310 in steps that shrank each frame, x and z unchanged.

## State touched

- Calls: [Fixed_Sqrt](Fixed_Sqrt.md), [SceneUnit_StartAfterimage](SceneUnit_StartAfterimage.md), [BattleAnim_StartMotion](BattleAnim_StartMotion.md)

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140317CDC.

## Open questions

? which sequence command starts it at a Jump command (the take-off pose was not read).
