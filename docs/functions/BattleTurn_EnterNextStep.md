# BattleTurn_EnterNextStep

- **Address:** `0x140203FDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleTurn_EnterNextStep(void)`
- **Callers:** sub_14020435C, sub_14020D5C4, sub_140210AF0 and five others (8 call sites)
- **Callees:** sub_1402607C0, sub_1401FA7D4, BattleMsg_Dispatch

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets battle state 37, the step that decides what follows a unit's turn step (its command menu again, the AI's next step or the end of the turn), and refreshes the selected unit.

## Behavior

- V: writes g_BattleState = 37 and clears dword_140D3A844, calls sub_1401FA7D4 on the selected scene unit (sub_1402607C0) and returns BattleMsg_Dispatch(6, ...).
- V: its callers include the end of the after-move sequence (sub_14020435C at 0x1402049E6, once the pickups, the move bonuses and the traps are done) and the end of an action's results (sub_14020D5C4, battle state 40, at 0x14020D722), and state 30 when the unit has moved (0x140212E43).
- V (tested limit 2026-12-21): a pending reaction released at the end of a move (sub_140206344 with g_BattleActionPhase 2) comes back through state 40 to this step, and the mover's turn goes on: a player unit's menu returns with moved yes, acted no, and an AI unit goes on to act.
- V (seen live 2026-12-21): after an action that knocked its target back, the next call of this step came from sub_14020D5C4 (return address 0x14020D727), with the pushed unit already on its new tile; this held when the action came last and the facing prompt followed. A pending reaction released from that call resolves, and the acting unit's turn then goes on to its facing prompt.

## State touched

- Calls: [BattleMsg_Dispatch](BattleMsg_Dispatch.md)

## Referenced by

- Called by: [sub_140206CE8](sub_140206CE8.md), [sub_14020A7F0](sub_14020A7F0.md)

## Notes

Whole function read (2026-12-21).

## Open questions

? what battle state 37 does for each kind of unit (player, AI, guest).
