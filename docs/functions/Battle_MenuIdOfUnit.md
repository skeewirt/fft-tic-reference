# Battle_MenuIdOfUnit

- **Address:** `0x14030DBAC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Battle_MenuIdOfUnit(unsigned int slot)`
- **Callers:** Battle_MenuOpen, Battle_MenuClose, sub_14020327C, sub_140203450, sub_14020A18C, sub_14022C5E0, sub_1402E32E8
- **Callees:** BattleMenu_PageOfUnit, SceneObject_FindByUnitIndex, sub_14030DB88

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers the command menu's id for a unit, with the pages of a rider.

## Behavior

- V: for a unit with bit 0x80 of +0x1B4 (it rides) whose scene object has bit 0 of byte +0x153 clear: page 0 becomes 46, 14 becomes 47, 19 becomes 48, 20 becomes 49.
- I: that bit of +0x153 means the pair has moved.

## State touched

- Calls: [BattleMenu_PageOfUnit](BattleMenu_PageOfUnit.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [sub_14030DB88](sub_14030DB88.md)

## Referenced by

- Called by: [sub_14020327C](sub_14020327C.md), [sub_140203450](sub_140203450.md)

## Open questions

None recorded.
