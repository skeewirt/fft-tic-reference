# EventFlagWait_Task

- **Address:** `0x14023589C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventFlagWait_Task(void)`
- **Callers:** Started as a task entry by EventScript_Run for opcode 0x8B.
- **Callees:** `sub_140235804`, SceneTask_Terminate

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The task started by event opcode 0x8B: waits frame by frame until g_ActionEffectBusy becomes zero, then ends.

## Behavior

- V: tags its task slot with the value 65 in qword_140D40B38[256 * dword_140D40948].
- V: then it calls sub_140235804 and ends through SceneTask_Terminate; the waiting below is done in sub_140235804 (corrected 2027-01-02). It sets the function slot g_TextCommandSlot (0x140D40940) to sub_1402737B8 and calls it once; for a task that is not slot 0 it zeroes task block fields 12 and 13 and calls through the slot pointer with 0.
- V: sub_1402737B8 sets dword_1418732C8 to 2 when it is 1, and returns the value.
- V: sub_140235804 then loops: waits one frame (SceneTask_WaitFrame), sets g_TextCommandSlot to sub_1402737D0 and calls it the same way; sub_1402737D0 returns g_ActionEffectBusy (0x140CDB824).
- V: the loop ends when that value is 0.
- V: on each pass the skip condition (the high dword of `qword_142FF9E08` nonzero and the high dword of `qword_142FF9E00` equal to 3) is checked; when it holds, it calls Effect_ClearCurrent (0x14031A7E0) and returns instead: the running effect is cleared.
- I: g_ActionEffectBusy is the value this task waits on, and the opcode record says EventScript_Run sets a flag to 1 before starting it.

## State touched

- Calls: [SceneTask_Terminate](SceneTask_Terminate.md)

## Referenced by

- Started by event opcodes: [0x8B](../opcodes/README.md)

## Notes

The opcode record for 0x8B (data/opcodes.jsonl) points here through `starts_task`.

## Open questions

What writes g_ActionEffectBusy. SceneUnit_ApplyModeAndAction calls sub_140235804 too.
