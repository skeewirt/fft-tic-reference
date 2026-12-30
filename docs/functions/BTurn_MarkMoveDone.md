# BTurn_MarkMoveDone

- **Address:** `0x140310548`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int __fastcall BTurn_MarkMoveDone(int slot, int moved, int ended)`
- **Callers:** `sub_140206CE8`, `sub_14020A7F0`, `sub_14020AD64` (`0x14020AF17`, the Wait branch), `sub_140210AF0`
- **Callees:** `BTurn_IsUnitDone`, `BTurn_FinishUnit`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Records that a unit has moved and / or has used or given up its action, and ends the turn when everything required is done.

## Behavior

- V: an empty slot (`unit[1] == 0xFF`) returns `-1`.
- V: `moved != 0` sets bit 0 of `unit[0x1B9]`.
- V: `ended != 0` sets `unit[0x1BA] = 1`; if `unit[0x1B9]` was exactly 1 it becomes 3 (move done + turn given up).
- V: then `BTurn_IsUnitDone(unit)` decides whether `BTurn_FinishUnit(slot)` runs (CT bonus + clear active flag).
- V: the Wait path calls it with `(slot, 0, 1)`.
- V: carrying out an action calls it with `(slot, 0, 1)` too, before the action is applied (sub_140206CE8): a unit that had moved has its turn closed (`unit[0x1B8] = 0`, its CT lowered) while its action is still to play.

## State touched

- Calls: [BTurn_IsUnitDone](BTurn_IsUnitDone.md), [BTurn_FinishUnit](BTurn_FinishUnit.md)

## Referenced by

- Called by: [sub_140206CE8](sub_140206CE8.md), [sub_14020A7F0](sub_14020A7F0.md), [sub_14020AD64](sub_14020AD64.md)

## Notes

V (read 2026-12-29): all four calls in the game pass `moved = 0, ended = 1` (Wait, an action, giving up the turn). The end of a
walk does not call this function: `sub_14020B90C` has its own copy of it for `moved = 1, ended = 0`, built in by the compiler
(`0x14020BA65`..`0x14020BA8B`): bit 0 of `unit[0x1B9]`, then `BTurn_IsUnitDone` and `BTurn_FinishUnit`.
`BTurn_MarkActionDone` (`0x1403105B0`) is the sibling that sets bit 1.

## Open questions

None.
