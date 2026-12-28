# SceneUnit_ReleasePartner

- **Address:** `0x1401FB398`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SceneUnit_ReleasePartner(uint8_t *node)`
- **Callers:** SceneUnit_ResetFields (SceneUnit_ResetFields) and the callers listed in the decompiler (sub_1401FDD7C, sub_1401FE59C, sub_14020B6DC, sub_140268F68, sub_140272D70 and others).
- **Callees:** SceneObject_FindBySlot, SceneUnit_ApplyStatusVisuals

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

When the unit node's low status bits equal 1, clears the unit's and its partner's status fields and calls the release routine for both.

## Behavior

- V: tests the low two bits of the byte at node +300; it does nothing unless they equal 1.
- V: reads the partner slot from the byte at node +320 and finds the partner node with SceneObject_FindBySlot.
- V: clears bit 1 of the dword at node +348, clears the low two bits of the byte at +300, sets the byte at +298 to 0 and the byte at +320 to 0.
- V: calls SceneUnit_ApplyStatusVisuals on the node found by the node's own slot byte at +8.
- V: when the partner node exists, clears the low two bits of the partner's byte at +300, sets the partner's byte at +320 to 0, and calls SceneUnit_ApplyStatusVisuals on the partner node found by the partner's slot byte at +8.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md)

## Referenced by

- Called by: [BattleMove_TakeBack](BattleMove_TakeBack.md), [EventBlock_ApplyOperands](EventBlock_ApplyOperands.md), [SceneUnit_PlaceUnseatedRider](SceneUnit_PlaceUnseatedRider.md), [SceneUnit_ResetFields](SceneUnit_ResetFields.md)

## Notes

The partner is a mount or its rider: bits 0 and 1 of +0x12C (+300) read 1 on a unit that rides and 2 on one that is ridden (SceneUnit_SeatRider sets them), +0x140 (+320) is the drawing slot of the other.

## Open questions

None known.
