# SceneUnit_StartAfterimage

- **Address:** `0x140266728`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_StartAfterimage(void *scene)`
- **Callers:** SceneUnit_StepSequence, MoveProgram_Rise, MoveProgram_Fall, MoveProgram_RiseWithSound
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns on a unit's afterimage trail: six copies of its sprite that follow its moves.

## Behavior

- V: sets +0x380 = 1 and fills six 8-byte entries with the current position words (+0x4C x, +0x4E height, +0x50 z); the first entry is at +0x384 (written through a pointer to +0x388, at -4, -2 and 0).
- V: in SceneUnit_StepSequence, sequence command 0xFF 0xBF calls it and 0xFF 0xBE clears +0x380; the movement programs Rise, RiseWithSound and Fall call it and clear +0x380 when they end.

## Referenced by

- Called by: [MoveProgram_Fall](MoveProgram_Fall.md), [MoveProgram_Rise](MoveProgram_Rise.md), [MoveProgram_RiseWithSound](MoveProgram_RiseWithSound.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md)
- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140266728. Seen on screen 2026-11-30 (a recording of a unit rising with the Jump landing motion): the unit is drawn as a vertical streak of copies while it rises and falls.

## Open questions

None recorded.
