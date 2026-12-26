# SceneUnit_SeatRider

- **Address:** `0x1401FB254`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_SeatRider(uint8_t *rider, uint8_t *mount)`
- **Callers:** SceneUnit_MountAtMoveEnd (2 sites)
- **Callees:** sub_140269BBC, SceneObject_FindBySlot, SceneUnit_ApplyStatusVisuals

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts one drawn unit on another: a rider on its mount.

## Behavior

- V: the flag byte +0x12C of the rider gets bit 0 set and bit 1 cleared, the mount's bit 1 set and bit 0 cleared; each unit's byte +0x140 takes the other's drawing slot (+8).
- V: the rider takes the mount's tile (+0x88, +0x89, +0x8A), its facing (+0x7C), the words +0x78 and +0x7A, the qword +0x4C with 10 less in the word +0x4E, the 16 bytes from +0x24 with 40,960 less in the dword +0x28 (its height: smaller is higher), and the word +0x1FE.
- V: clears the rider's byte +0x12A, sets bit 1 of its status visual word +0x15C, then calls SceneUnit_ApplyStatusVisuals for both.
- V: bits 2 and 3 of +0x12C are not touched: they hold bits 0 and 1 from before a move, for BattleMove_TakeBack.
- V: the two flags are what draws a rider: with them cleared and the battle records still linked, the rider was not drawn at all (seen live 2026-12-26).

## State touched

- Calls: [sub_140269BBC](sub_140269BBC.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md)

## Referenced by

- Called by: [SceneUnit_MountAtMoveEnd](SceneUnit_MountAtMoveEnd.md)

## Notes

Name is ours. Source: exe code read 2026-12-26. Read whole. SceneUnit_BuildFromQueueEntry clears bits 0 and 1 (0x14026F073), so a unit built again has to be seated again.

## Open questions

None recorded.
