# EventUnitStatus_PutBack

- **Address:** `0x14024138C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EventUnitStatus_PutBack(int slot, int reference)`
- **Callers:** EventScript_Run, EventUnitStatus_RunMembers
- **Callees:** SceneVar_Read, SceneCallback_Dispatch, BattleUnit_SetStatusVisual, Battle_StatusResolve, EventUnitStatus_RefreshNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

When an event script in a battle ends (or an instruction asks for it), gives a unit back what EventUnitStatus_SaveAndHide stored: its statuses, HP, side and counters. What the script wrote into those fields meanwhile is gone.

## Behavior

- V: does nothing while a battle has trigger rows (g_BattleTriggerChainCount) and g_BattleMapWords[scene variable 39] is negative, or when the store byte +924 + slot is not 1 (nothing stored, or given back already).
- V: works out which statuses the script added (in +0x61 now and not in the stored copy) and which it took away, then writes back from the store: +0x57, +0x1EF and +0x61 (five bytes each), the 16 countdown bytes +0x66, the HP word +0x30, the side byte +5 and the KO counter +7. The copy of the side at +0x1EE is not stored and not written.
- V: for each of the 40 statuses: BattleUnit_SetStatusVisual(status + 1, 0, slot) for one the script had added, (status + 1, 1, slot) for one that was hidden or taken away; both through SceneCallback_Dispatch.
- V: the store byte +945 + slot is a status asked for by an event instruction (EventUnitStatus_SetBit): it goes into the pending sets now, after the rest was put back, and Battle_StatusResolve applies it, so that one stays. 1 also sets HP to 1; 18 clears byte +42.
- V: the charge counter +0x18D gets its stored value when +0x61 has Readying, Jumping or Performing (mask 0x0D), else 0xFF. The store byte +924 + slot becomes 2, then EventUnitStatus_RefreshNode(reference).
- V (seen live 2026-12-29): a script wrote 0x84 into +5 and +0x1EE of a unit; 0.4 s later, at its end, +5 was 0x80 again and +0x1EE still 0x84.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [SceneCallback_Dispatch](SceneCallback_Dispatch.md), [BattleUnit_SetStatusVisual](BattleUnit_SetStatusVisual.md), [Battle_StatusResolve](Battle_StatusResolve.md), [EventUnitStatus_RefreshNode](EventUnitStatus_RefreshNode.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Referenced by

- Called by: [EventUnitStatus_RunMembers](EventUnitStatus_RunMembers.md)
- Observed behaviours: [StatusBitWritersAndTheRemovalPath](../behaviors/StatusBitWritersAndTheRemovalPath.md)

## Notes

Name is ours. Whole function read.

## Open questions

? the two flag bits of the store word +1008.
