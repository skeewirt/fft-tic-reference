# StatusLabelOverAHitUnit

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a status an action added or removed is shown over the hit unit (the styled name with its icon): the unit's label task queues one BattleSignal id per status from the result block's two 40-bit sets, then pops and draws them one at a time.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [ResultLabel_QueueFromUnit](../functions/ResultLabel_QueueFromUnit.md) | V | With the result flag 0x08 (block +39) and no KO added (block +29 bit 0x20), every set bit of the added set (block +29..+33) and the removed set (block +34..+38) queues tbl_StatusBattleSignal[id] (\| 0x80 when removed) at task +476; the count is task +469, at most 0x1B; a table byte of 0 queues nothing. |
| <a id="2"></a>2 | [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md) | V | After the number labels, each call takes the entry at task +476[count - 1], decrements the count and draws it as label kind 96 (added) or 112 (removed). |
| <a id="3"></a>3 | [BattleLabel_ShowStatusSignal](../functions/BattleLabel_ShowStatusSignal.md) | V | Fills the label node with the BattleSignal row's title and the icon of the UIStatusEffect row whose field +24 names that BattleSignal key (keys 1..1005 scanned). |
| <a id="0"></a>0 | [Battle_TurnStep](../functions/Battle_TurnStep.md) | V | The task is the unit's scene object (SceneObject_FindBySlot of the unit's slot): Battle_TurnStep calls Battle_ApplyActionResult(slot) and then ResultLabel_QueueFromUnit for that slot's scene object, one unit at a time, for the units the action's results name. The unit that acts gets no fill when the action names only others. |
| <a id="1b"></a>1b | [ResultLabel_QueueFromUnit](../functions/ResultLabel_QueueFromUnit.md) | V | At its end, when no label shows (task byte +832 = 0) it sets the word +838 to 0 and calls ResultLabel_ShowNext; ResultLabel_ShowNext sets +832 = 1 while a label shows. The number labels to show are the dword flags at task +472. |

## Open questions

? when exactly the callers of ResultLabel_QueueFromUnit run relative to the hit animation.
