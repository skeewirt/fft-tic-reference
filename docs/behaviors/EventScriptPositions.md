# EventScriptPositions

- **Kind:** observed behaviour
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventScript_Run](../functions/EventScript_Run.md), [EventScript_FindInstruction](../functions/EventScript_FindInstruction.md), [EventScript_FindOpcode](../functions/EventScript_FindOpcode.md), [EventSubScript_RunTask](../functions/EventSubScript_RunTask.md), [EventScript_LoadIntoBuffer](../functions/EventScript_LoadIntoBuffer.md), [sub_140243A60](../functions/sub_140243A60.md), [g_EventScriptPtr](../globals/g_EventScriptPtr.md), [g_EventScriptBuffer](../globals/g_EventScriptBuffer.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the running event's script is addressed: by a signed 32-bit offset from the head of the event buffer (its 4-byte size word included) or by a full address. The size of the static buffer, 10,240 bytes, is the only limit on a script's length.

## Behavior

- V: EventScript_Run keeps its position in a 32-bit local and sign-extends it at each read; the searches for a marker or an opcode take and return 32 bits.
- V: no instruction holds an offset. The jumps name a marker by a number of 8 bits and search for it.
- V: a task an instruction starts (a parallel block, a unit move, a camera move) gets the full address of its operands; the runner of a parallel block walks on from that address.
- V: EventMoveTargets_Rewrite writes into the loaded script, so an image that has run may differ from its file.
- V: a battle's capture holds the first 10,240 bytes of the buffer and the loaded event's number, no position. After a restore a script starts at its first instruction.

## Open questions

None recorded.
