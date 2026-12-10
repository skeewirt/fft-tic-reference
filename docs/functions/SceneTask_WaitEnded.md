# SceneTask_WaitEnded

- **Address:** `0x1402F7F4C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *SceneTask_WaitEnded(int task)`
- **Callers:** EventScript_Run (at its start, for tasks 2 to 13), the event opcode helpers
- **Callees:** SceneTask_WaitFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Waits until a task of the second task table has ended.

## Behavior

- V: waits one frame at a time (SceneTask_WaitFrame) while the task's runnable word (qword 18 of the task's block of 256 qwords in the task table) is non-zero.

## State touched

- Calls: [SceneTask_WaitFrame](SceneTask_WaitFrame.md)

## Referenced by

- Called by: [BattleMenu_ConfirmListEntry](BattleMenu_ConfirmListEntry.md)

## Open questions

None recorded.
