# EventUnitStatus_SetBit

- **Address:** `0x140241BD0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventUnitStatus_SetBit(int64_t ref, int bit, int flag)`
- **Callers:** EventUnitStatus_ApplyTask (eight call sites, 0x1402419BB to 0x140241B0B). A data reference at 0x143D384B8 was not traced.
- **Callees:** EventRef_ResolveSlot, ScenePreview_IndexOfSlot, SceneCallback_Dispatch (Battle_StatusResolve is set as the callback and runs through it)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds or removes one status of the unit a script reference names: clears the unit's pending status sets, sets the one bit, and runs Battle_StatusResolve(index, 1) through the scene callback dispatch.

## Behavior

- V: resolves ref with EventRef_ResolveSlot, passing the bit number as the flag argument (that routine does not use it). Returns with no change when the result is 2000.
- V: takes ScenePreview_IndexOfSlot of the slot. Returns with no change when the index is -1 or 2000.
- V: for an index from 0 to 20 the row is g_PreviewUnitTable plus 512 times the index. For an index from 21 to 255 the row pointer is set to null, and the stores below then go through that null pointer (not confirmed by a run).
- V: clears the five bytes at row +475 to +479 and the five bytes at row +480 to +484: the pending status add and remove sets of the unit (its result block at +446, +29 and +34; Battle_StatusApply, Status_FilterPendingSets).
- V: sets bit number bit in a bitmap: byte (bit divided by 8) of the add set at row +475 when flag is not zero, or of the remove set at row +480 when flag is zero. The bit value is 1 shifted by (bit modulo 8).
- V: the bit counts from the low bit of each byte, while the status sets count from the high bit (Status_FilterPendingSets and Battle_StatusApply test 0x80 >> (status % 8)). So operand bit b is status 8 * (b / 8) + 7 - (b % 8). The constants EventUnitStatus_ApplyTask passes name: 5 = status 2 (KO), 6 = status 1 (Crystal), 8 = status 15 (Chest), 16 = status 23 (Critical), 31 = status 24 (Poison).
- V: stores Battle_StatusResolve in the callback qword_140D40940 and returns SceneCallback_Dispatch(2, index, 1, 0). Mode 2 passes two values, so the call is Battle_StatusResolve(index, 1). Mode 1 makes Status_FilterPendingSets skip what it does only for mode 0: dropping adds the unit is immune to (+0x5C), holds innately (+0x57) or, for statuses 0 to 23, already has (+0x61), the +5 bit 2 group mask and the blocked-by table. Still applied: the guest mask (unit +436 negative) and, for the remove set, only statuses applied in battle (+0x1EF) and not innate.
- V: the pending sets are left holding the one bit (Battle_StatusResolve copies the sets it found back at its end).
- V: seen live 2026-12-08 (the same sequence run for a unit in a random battle: pending add bit of Poison, Battle_StatusResolve(record, 1) through mode 2): the unit showed the Poison icon at once, and at the end of its next turn it lost 9 HP of 76 (one eighth of its maximum).

## State touched

- Calls: [EventRef_ResolveSlot](EventRef_ResolveSlot.md), [ScenePreview_IndexOfSlot](ScenePreview_IndexOfSlot.md), [SceneCallback_Dispatch](SceneCallback_Dispatch.md), [Battle_StatusResolve](Battle_StatusResolve.md)

## Referenced by

- Called by: [EventUnitStatus_ApplyTask](EventUnitStatus_ApplyTask.md)

## Notes

EventRef_ResolveSlot followed by ScenePreview_IndexOfSlot turns a script unit reference into a battle unit record number (0 to 20): seen live 2026-12-08, reference 32 gave record 1 (Wiegraf, job 32) in the Chronicle replay of event 43.

## Open questions

What the null row pointer does for indexes 21 to 255 (the code writes through it).
