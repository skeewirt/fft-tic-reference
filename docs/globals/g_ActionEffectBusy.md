# g_ActionEffectBusy

- **Kind:** global
- **Address:** `0x140CDB824`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

int32: not 0 while an action's effect is busy: each battle frame sets it to 2 when EffectSequence_Run reports a running entry and 0 when not (sub_140210AF0, esi = 2 there), 1 while the effect's data still loads (EventDataLoad_Poll busy); the action and status tasks also OR in a scene unit's byte +0x8B. Sprite sequence commands 0xFF 0xD3 / 0xD6 jump on it (SceneUnit_StepSequence): the stock sword swing holds its last frame with 0xD6 0xFE until it is 0; EquipSprite_BuildPieces reads it too

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Open questions

None recorded.
