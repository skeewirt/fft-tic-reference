# EventUnit_WaitIdle

- **Address:** `0x14023577C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 EventUnit_WaitIdle(int ref, char flag)`
- **Callers:** EventScript_Run (opcode 0x29)
- **Callees:** EventRef_ResolveSlot, SceneTask_WaitFrame, SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Event opcode 0x29's wait: waits until the unit named by a script reference has finished its current motion or move.

## Behavior

- V: slot = EventRef_ResolveSlot(ref, flag); with 2000 (nothing matches) it returns at once.
- V: otherwise it waits frame by frame while the slot's scene object (SceneObject_FindBySlot) exists and its byte +168 is non-zero, and stops early when a fade of mode 3 runs (g_ScreenFade high dword set and g_ScreenFadeMode high dword 3).
- V (seen live 2026-12-07): event 43 run in a random battle stopped here for good on its reference 1, which resolved to Ramza's scene slot (5) in that battle; his object never went idle for the script.

## State touched

- Calls: [EventRef_ResolveSlot](EventRef_ResolveSlot.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Open questions

None recorded.
