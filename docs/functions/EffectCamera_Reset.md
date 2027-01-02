# EffectCamera_Reset

- **Address:** `0x140381A54`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_Reset(void)`
- **Callers:** Effect_RunStateMachine, Effect_ClearCurrent, EffectSequence_HitFlashSprites, PermanentVfx_InitTables
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the camera as it is now for the effect camera's angles, focus and zoom: as the start of the effect, the start of a movement, its end and the present place.

## Behavior

- V: the angles (renderer +147676.., kept in 0..4095) go to qword_143C51C78, C80, C88 and C90, the focus (+147700.. >> 12) to xmmword_143C51CA8, CB8, CC8 and CD8, the zoom (+147660..) to xmmword_143C51CF0, D00, D10 and D20; in each row the order is movement start, end, now, start of the effect.

## Referenced by

- Called by: [EffectSequence_HitFlashSprites](EffectSequence_HitFlashSprites.md), [Effect_ClearCurrent](Effect_ClearCurrent.md), [Effect_RunStateMachine](Effect_RunStateMachine.md), [EventFlagWait_Task](EventFlagWait_Task.md), [PermanentVfx_InitTables](PermanentVfx_InitTables.md)

## Notes

Name is ours (was sub_140381A54).

## Open questions

None recorded.
