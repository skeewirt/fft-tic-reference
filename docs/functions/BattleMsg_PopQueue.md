# BattleMsg_PopQueue

- **Address:** `0x14020558C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleMsg_PopQueue(void)`
- **Callers:** BattleAction_Kickoff (0x14020D06E), sub_140210AF0 (0x140212BA1, the battle state machine)
- **Callees:** BattleMsg_Dispatch

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the newest entry of the battle message queue: sets the battle state to 47 and hands the last entry to BattleMsg_Dispatch(17, code, unit, value, 1, 0). Returns 0 when the queue is empty, else 1.

## Behavior

- V: g_BattleState = 47 on every call; with g_BattleMsgQueueCount 0 it returns 0.
- V: otherwise it decrements the count and dispatches the entry at the old count - 1, so the queue is shown last in, first out.
- V: BattleMsg_Dispatch kind 17 with code 39 and value 127 writes text token 0x5099 (C_Mes_Id_Sample row 10153, '<string=lstr0> CT dropped to 0') into menu step 50's token word (0x140809FA2) and starts BattleMenu_RunStep through sub_140238360, which reads the word later as a scene task (seen live 2026-12-09 with a hardware watch: written at 0x1402390FB, read at 0x14023828B).
- V: then clears dword_140D3A844.
- V (2026-12-26): one target can put up to 18 lines in the queue (11 kinds, then up to 7 of things stolen or broken); the queue is taken from its end, so the last target's lines come first, and a full queue drops what does not fit.
- V (2026-12-26): of an entry (BattleMsgQueueEntry) the bytes +2 to +7 are neither written nor read.

## State touched

- Calls: [BattleMsg_Dispatch](BattleMsg_Dispatch.md)
- Reads: [g_BattleMsgQueue](../globals/g_BattleMsgQueue.md), [g_BattleMsgQueueCount](../globals/g_BattleMsgQueueCount.md)
- Writes: [g_BattleMsgQueueCount](../globals/g_BattleMsgQueueCount.md)

## Referenced by

- Called by: [sub_140210AF0](sub_140210AF0.md)
- Observed behaviours: [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Notes

The name is ours (IDB: sub_14020558C; the page sub_14020558C before 2026-12-09). 112 bytes; the queue base and count are its only data. One entry per call, so the queue drains at the calling scene task's pace.

## Open questions

None recorded.
