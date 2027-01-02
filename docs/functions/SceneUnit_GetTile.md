# SceneUnit_GetTile

- **Address:** `0x140272D28`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SceneUnit_GetTile(int16 slot, short tile[3])`
- **Callers:** EffectCamera_SetAnglesTarget, EventMoveTargets_Rewrite
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the tile a scene unit stands on by its drawing slot: x, level, y.

## Behavior

- V: walks the scene object list for the slot and writes the unit's bytes +0x88 (x), +0x8A (level) and +0x89 (y) as three words; 1 when found, 0 (nothing written) when not.

## Referenced by

- Called by: [EffectCamera_SetAnglesTarget](EffectCamera_SetAnglesTarget.md), [EventMoveTargets_Rewrite](EventMoveTargets_Rewrite.md)

## Notes

Name is ours (was sub_140272D28).

## Open questions

None recorded.
