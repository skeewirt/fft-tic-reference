# EventThread_Main

- **Address:** `0x1402F3698`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void __noreturn EventThread_Main(int *index)`
- **Callers:** Boot_StartThreads (as the start routine of each task thread)
- **Callees:** `_setjmp`, the task entry function, EventThread_Yield

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The body each of the 17 task threads runs (Boot_StartThreads creates them, 'task00'..'task16'): it calls its task's entry function, and calls it again whenever it returns.

## Behavior

- V: the thread's record is the 288-byte entry `index` of the table at `unk_143791D70`; the loop never ends.
- V: each pass, when the pending target (+0) differs from the entry (+8) or the flag at +280 is set, it takes the entry as the target and clears the flag.
- V: with a target it calls `_setjmp` on the record's jump buffer (+16); on the direct return (0) it stores `index` in both current-task indices (`dword_140D40948`, `dword_14184B22C`) and calls the target; with none it yields (EventThread_Yield(0)).
- V: when the entry function returns, the loop runs again at once and calls the same entry from its start, without waiting a frame: a task function must end itself (SceneTask_Terminate / EventTask_Terminate long-jump back to the setjmp point) or wait (SceneTask_WaitFrame, EventTask_WaitFrame); one that returns runs again in the same frame, over and over.

## State touched

- Calls: [EventThread_Yield](EventThread_Yield.md)

## Notes

SceneTask_Start and EventTask_Start write the entry (+8) and the flags; EventThread_Yield and EventThread_ReturnToEntry long-jump back into this loop.

## Open questions

None recorded.
