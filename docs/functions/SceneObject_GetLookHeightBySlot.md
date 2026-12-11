# SceneObject_GetLookHeightBySlot

- **Address:** `0x140273698`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int SceneObject_GetLookHeightBySlot(__int16 slot)`
- **Callers:** BattleAnim_SelectWeaponMotion, EffectFlash_Start, EffectPalette_Step, sub_14026A7B8, sub_140317A0C
- **Callees:** SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the sprite height byte of the look of the scene object in a slot, or 0 when the object is missing or hidden.

## Behavior

- V: finds the scene object with SceneObject_FindBySlot; when it exists, flag bits 0x09 of byte +352 are clear and bit 0x04 of byte +348 is clear, returns byte +3 of the look's SpriteLookAttributes row (the object's look is byte +10), else 0.
- V: callers use the value as a height in half units: BattleAnim_SelectWeaponMotion compares the target height minus half of it with +-12 to pick the lower, level or higher weapon motion; Ai_CollectObstacleUnits, SceneUnit_MeasureRange, Ai_TryTargetTile, EffectFlash_Start and EffectPalette_Step also call the accessors.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Notes

Stock values: 36 for 167 looks, 60, 120 and 0 (a sprite height in half units).

## Open questions

None recorded.
