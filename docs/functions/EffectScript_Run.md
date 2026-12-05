# EffectScript_Run

- **Address:** `0x14031D658`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char EffectScript_Run(short slot)`
- **Callers:** the effect state machine
- **Callees:** the opcode handlers, reached only through tbl_EffectScriptHandlers (registry EffectScriptOpcodes)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the opcodes of one effect script until it yields or ends.

## Behavior

- V: the script context of a slot is a 312-byte record (156 words); +6 is the instruction offset and +8 the script base pointer.
- V: loops: opcode = the word at the instruction offset masked with 0x1FF, handler = the 120-slot table (0x1406830F0), called with the context.
- V: a handler result of 0 yields for this frame (the function returns 1), a non-zero result goes on with the next opcode and a result of 2 ends the script (clears the running-script global and returns 0).
- V: with the stepping flag 1 (dword_1407B0758) and no pause it first saves the instruction position (+296 base, +304 offset); with the pause manager flag 8 or the stepping flag 2 it runs from the saved position and puts the position back afterwards, so the frame's instructions run a second time without the script advancing. Handlers with effects test the same two flags and only advance in that pass (read in EffectScript_OpSpawnChild and EffectScript_OpLoadPhysics).

## Referenced by

- Reads file formats: [EffectFile](../formats/EffectFile.md)
- Resolves registries: [EffectScriptOpcodes](../registries/EffectScriptOpcodes.md)

## Notes

Name is ours. The table has 120 slots although the opcode is masked with 0x1FF.

## Open questions

None recorded.
