# EffectCamera_SetFocusTarget

- **Address:** `0x140381F50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_SetFocusTarget(short mask, int key, int frames, int point[3])`
- **Callers:** EffectScript_OpRunTimeline, EffectScript_RunTargetCameraKeys
- **Callees:** BattleMap_GetTileRecord, SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the effect camera's target focus point from a camera key, by the mode in bits 5..8 of the key's mask.

## Behavior

- V: the second argument is the target index, as for EffectCamera_SetAnglesTarget. Mode 0 takes that target's point: a tile (28 x + 14, -12 x height, 28 y + 14 through BattleMap_GetTileRecord) or its unit's scene object; the key's three words are added; the result goes to xmmword_143C51CB8.
- V: when SceneObject_FindBySlot answers null (no unit of that number), it reads the point from the addresses 0, 2 and 4: a fault at 0x1403822F5 (seen live 2026-12-28).

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md), [EffectSequence_HitFlashSprites](EffectSequence_HitFlashSprites.md)

## Notes

Name is ours (was sub_140381F50).

## Open questions

? the other modes.
