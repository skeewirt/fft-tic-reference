# Battle_CheckOutcome

- **Address:** `0x14030FC00`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_CheckOutcome(void)`
- **Callers:** BattleMsg_Dispatch (twice, kind 8), BattleEventCond_Eval (op 22)
- **Callees:** Unit_HasStatusGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The stock win / lose test of a battle: 0 = won, 1 = goes on, -1 = lost. The battle's end check and the trigger-row opcode 22 call it.

## Behavior

- V: walks the 21 battle unit records (g_PreviewUnitTable, 0x141853CE0, 512 bytes each) twice; the side of a record is +0x1EE & 0x30 (non-zero = enemy).
- V: first walk, key units only: present (+1 != 0xFF), +0x1EE & 3 == 3, +0x1B5 != 0xFF; such a unit counts as down when Unit_HasStatusGroup(unit, 1) is set or +0x1B5 == 0x80. A key player-side unit down -> -1; else a key enemy down -> 0.
- V: second walk, when no key unit is down: every present unit not in status group 0 (Unit_HasStatusGroup(unit, 0) == 0) counts for its side. No player-side unit counted -> -1; else 1 when an enemy is counted, 0 when none is.
- I: status group 0 is the out-of-the-fight set (KO, Crystal, Chest, Stone ...) and group 1 the set that takes a key unit out; the masks are data (g_StatusGroupMasks, built by Status_BuildFlagMasks) and were not decoded here.
- I: the key units are the story characters (unit type nibble 11 has both low bits set; generics are 8, enemies 0x18), so Ramza falling loses the battle and a boss falling wins it.
- V: BattleMsg_Dispatch kind 8 (after an action) starts event 400 on -1 and event 402 on 0 (see that sheet); BattleEventCond_Eval op 22 is true on 0.

## State touched

- Calls: [Unit_HasStatusGroup](Unit_HasStatusGroup.md)

## Referenced by

- Called by: [BattleEventCond_Eval](BattleEventCond_Eval.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md)
- Observed behaviours: [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

The name is ours (IDB: sub_14030FC00). Two loops of 21 records each, from the record's +0x1EE byte (0x141853ECE) with a 512-byte stride; reads +0x01 as +0x1EE - 493 and +0x1B5 as +0x1EE - 57.

## Open questions

? which statuses status groups 0 and 1 hold (the mask bytes are data).
