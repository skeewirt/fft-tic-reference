# EffectCamera_SetFocusTarget

- **Address:** `0x140381F50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_SetFocusTarget(short mask, int target, int frames, int point[3])`
- **Callers:** EffectScript_OpRunTimeline, EffectScript_RunTargetCameraKeys, EffectSequence_HitFlashSprites
- **Callees:** BattleMap_GetTileRecord, SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the effect camera's target focus point from a camera key, by the mode in bits 5..8 of the key's mask.

## Behavior

- V (2027-01-02, code, and run outside the game for all 16 values): the key's three numbers are added to a point: 0x000 the target of this run (the second argument, as for EffectCamera_SetAnglesTarget), 0x040 nothing (a fixed point of the map), 0x080 the middle of the map at height 0, 0x0C0 the focus now, 0x100 the focus when the effect began, 0x140 the caster, 0x180 the mean of the targets' units (a tile among the targets adds nothing but is counted), 0x1C0 the tile aimed at. A unit counts with its scene position, a tile with (28 x + 14, -12 x height, 28 y + 14).
- V: 0x000 also makes the focus now the start of the movement; the others start from where the last movement ended. Every other value changes nothing, and the channel stays free.
- V: the end goes to xmmword_143C51CB8, the movement (mask & 0x1E00) to dword_143C51C98, the frames to dword_143C51C9C (EffectCamera_Step).
- V: when SceneObject_FindBySlot answers null (no unit of that number), it reads the point from the addresses 0, 2 and 4: a fault at 0x1403822F5 (seen live 2026-12-28).

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md), [EffectSequence_HitFlashSprites](EffectSequence_HitFlashSprites.md)

## Notes

Name is ours (was sub_140381F50).

## Open questions

None recorded.
