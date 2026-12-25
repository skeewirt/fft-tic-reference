# AiLeavesOutHiddenUnits

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_AITurnPrepare](../functions/Battle_AITurnPrepare.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md), [Ai_NearestUnit](../functions/Ai_NearestUnit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which units the battle AI does not plan for: Ai_LeavesUnitOut(slot) answers 1 for them.

## Behavior

- V: an empty record, a Crystal or a Chest, and a unit whose +0x1B4 has bit 0x40.
- V: a unit of the other side with Invisibility (+0x63 bit 0x10). A rider (+0x1B4 bit 7) whose mount has the bit too is not left out (the jump at 0x1403217A9).

## Open questions

None recorded.
