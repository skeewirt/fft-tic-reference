# SceneUnit_MoveAlongFacing

- **Address:** `0x14026B2CC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SceneUnit_MoveAlongFacing(int16_t *scene, char amount)`
- **Callers:** SceneUnit_StepSequence
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shifts a unit's sprite offset forward along its facing by a signed amount (a sprite sequence step).

## Behavior

- V: by the facing quadrant (word +0x7C & 0xC00): 0 subtracts the amount from the word +0x60, 0x400 subtracts it from +0x5C, 0x800 adds it to +0x60, 0xC00 adds it to +0x5C (the words at [rcx+5Ch] and [rcx+60h]); returns the amount.

## Referenced by

- Called by: [SceneUnit_StepSequence](SceneUnit_StepSequence.md)
- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_14026B2CC. Called for the sequence commands 0xFF 0xFA (with its third byte), 0xFF 0xCD (-2), 0xFF 0xCE (-1), 0xFF 0xD1 (+2) and 0xFF 0xD2 (+1).

## Open questions

None recorded.
