# SceneUnit_IsNotOwn

- **Address:** `0x1401FF578`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool SceneUnit_IsNotOwn(const SceneUnit *unit)`
- **Callers:** sub_1401FF5C8, sub_14020327C, sub_14020401C, sub_1402041D8
- **Callees:** sub_1402175F8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether a unit of the battlefield is somebody other than the player's own party: an enemy, or a guest.

## Behavior

- V: reads the battle record at the scene object's +328. A set bit 0x10 or 0x20 of its byte +494 (the side) answers yes.
- V: a save record number (battle record +2) below 50 answers no.
- V: 50 or more answers yes, with one exception: when sub_1402175F8(0) holds, the unit whose battle record byte +0 is 2 counts as the player's own.
- V: no unit answers no.

## Referenced by

- Called by: [Battle_ShowJobLevelUp](Battle_ShowJobLevelUp.md), [Battle_ShowUnitLevelUp](Battle_ShowUnitLevelUp.md), [sub_14020327C](sub_14020327C.md)

## Notes

Was sub_1401FF578. Read in the disassembly (2027-01-01).

## Open questions

? what sub_1402175F8 asks (it looks up 2010, 2020 or 2030 by its argument).
