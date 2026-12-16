# DeepDungeon_FinishLightChange

- **Address:** `0x14020D730`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int DeepDungeon_FinishLightChange(void)`
- **Callers:** sub_140210AF0
- **Callees:** MapBlock_LoadTask, SceneObject_FindBySlot, SceneUnit_ApplyStatusVisuals

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Waits for the map's light to be loaded again, then gives the units their status colours back.

## Behavior

- V: calls MapBlock_LoadTask with 118 until it is done; then SceneUnit_ApplyStatusVisuals on the units of slots 0 to 15, and dword_142FCF860 is cleared.

## State touched

- Calls: [MapBlock_LoadTask](MapBlock_LoadTask.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md)

## Open questions

None recorded.
