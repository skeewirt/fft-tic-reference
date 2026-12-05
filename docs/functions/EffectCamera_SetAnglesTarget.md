# EffectCamera_SetAnglesTarget

- **Address:** `0x140381C08`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_SetAnglesTarget(short mask, int key, int frames, short angles[3])`
- **Callers:** EffectScript_OpRunTimeline, EffectScript_RunTargetCameraKeys
- **Callees:** sub_140272D28, sub_140381B58

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the effect camera's target angles from a camera key, by the mode in bits 5..8 of the key's mask.

## Behavior

- V: the second argument is the target index (the high word of the key frame EffectCamera_FindTargetTimelineKey returns; 0 in the main timeline). Mode 0: the angles toward that target's unit or tile (the effect unit list; sub_140272D28, sub_140381B58), plus the key's three words, kept to 12 bits (4096 a turn); 32: the key's words plus the renderer's view angles (g_CharaRenderer +147678 / +147680); 64: the second word turned the short way (+-2048); 96 and 192: from other saved angles (qword_143C51C90, renderer +147676).

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md)

## Notes

Name is ours (was sub_140381C08). The target goes to qword_143C51C80.

## Open questions

? modes above 192 and the use of bits 9..12.
