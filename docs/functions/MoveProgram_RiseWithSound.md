# MoveProgram_RiseWithSound

- **Address:** `0x140318758`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_RiseWithSound(void *scene)`
- **Callers:** sub_14026CAA4 (through g_SceneMovePrograms[17])
- **Callees:** sub_140262CAC, Fixed_Sqrt, SceneUnit_StartAfterimage, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Movement program 17: like MoveProgram_Rise, lifts the sprite off the screen with sound cue 0x26; does nothing when the sprite is already up there.

## Behavior

- V: state 0 sets bit 0x200 of the flag dword +0x160 (bts bit 9); when 288 - ground height is not above the sprite's current height above the ground it ends the program at once.
- V: otherwise launch speed = Fixed_Sqrt(2 x g_SceneGravity x (288 - ground height)), frame count = speed / g_SceneGravity, afterimage trail on, SoundCue_Play(0x26) unless the scene unit's +0x8F has bit 0x02.
- V: each frame height += velocity, velocity += g_SceneGravity, until the count runs out.
- V (seen live 2026-11-30, a Jump to the empty tile (9, 12): from (9, 15)): for the landing of a Jump (the sprite already at -310) it wrote the same height twice and ended.

## State touched

- Calls: [Fixed_Sqrt](Fixed_Sqrt.md), [SceneUnit_StartAfterimage](SceneUnit_StartAfterimage.md), [SoundCue_Play](SoundCue_Play.md)

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140318758.

## Open questions

None recorded.
