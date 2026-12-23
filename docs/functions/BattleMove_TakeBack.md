# BattleMove_TakeBack

- **Address:** `0x14020B6DC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMove_TakeBack(void *scene_unit)`
- **Callers:** sub_140210AF0
- **Callees:** sub_14020B614, SceneObject_FindBySlot, SceneUnit_ApplyStatusVisuals, SceneUnit_ReleasePartner

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a unit back where it stood before its move (the command menu's 'Reset Move'), with the mount it had left or the mount it had got on.

## Behavior

- V: the tile, height layer and facing the unit had come from the copies in its scene object (+144..+146 and +160, read by sub_14020B614, which also puts +320 and the ride state's two low bits of +300 back and calls Unit_SetTile).
- V: the ride state is the low two bits of scene +300 (0 on foot, 1 riding, 2 ridden) and the state before the move the next two bits; when they differ the partner (the slot in scene +320) is put on or taken off again and its picture refreshed.
- V: sub_140210AF0 calls it in battle state 77 for the unit being played and then clears its record's moved byte (+0x1B9) and opens the choice of a tile again (sub_140203AB4); and in another state when the pending command is 8 or 255 and scene +293 has no bit 3.
- V: sub_140203AB4 (the Move row chosen) goes to state 77 only when the moved byte is exactly 1; any other value opens the choice of a tile (state 12).
- V (seen live 2026-12-22): with the moved byte written to 3 the menu's first row reads 'Move', not 'Reset Move', and lets the unit move once more.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md), [SceneUnit_ReleasePartner](SceneUnit_ReleasePartner.md)

## Notes

Whole function read.

## Open questions

? the second state that calls it (its battle state number was not read).
