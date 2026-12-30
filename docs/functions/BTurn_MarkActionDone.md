# BTurn_MarkActionDone

- **Address:** `0x1403105B0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int __fastcall BTurn_MarkActionDone(int slot)`
- **Callers:** `BattleTurn_EventCheck`, `sub_140206CE8`, `sub_14020B90C` (`0x14020BBB9`)
- **Callees:** `BTurn_IsUnitDone`, `BTurn_FinishUnit`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks a unit's move as final (it cannot be taken back any more) and ends the turn when everything required is done. The name
is older than that reading.

## Behavior

- V: an empty slot (`unit[1] == 0xFF`) returns `-1`.
- V: sets bit 1 of `unit[0x1B9]` (`|= 2`).
- V: then calls `BTurn_IsUnitDone`; when true, `BTurn_FinishUnit(slot)` runs.
- V: called from the end of a walk, `sub_14020B90C`, at `0x14020BBB9`: when the after-move step (`sub_140271AC0`: Lifefont and the
  like, a crystal or chest) returned something, or when bit 3 of the scene object's byte `+0x125` is set and its type bits are not 1.
- V: called from `sub_140206CE8` (`0x140206EC9`) once an action is carried out, and from `BattleTurn_EventCheck` for a unit that has
  moved when a battle event starts.
- V (seen live): with `+0x1B9` = 1 the first row of the unit's menu reads "Reset Move", with 3 it reads "Move".

## State touched

- Calls: [BTurn_IsUnitDone](BTurn_IsUnitDone.md), [BTurn_FinishUnit](BTurn_FinishUnit.md)

## Referenced by

- Called by: [BattleTurn_EventCheck](BattleTurn_EventCheck.md), [sub_140206CE8](sub_140206CE8.md)

## Notes

Together with `BTurn_MarkMoveDone` this implements the "move + action, then turn ends" rule: the turn ends when
`+0x1B9 & 3 == 3`, when the partner has finished, or when `+0x1BA` is set.

## Open questions

None recorded.
