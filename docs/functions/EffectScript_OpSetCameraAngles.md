# EffectScript_OpSetCameraAngles

- **Address:** `0x14031AED8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSetCameraAngles(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x0B)
- **Callees:** Camera_SetAngles

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x0B: sets the camera angle vector.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: Camera_SetAngles with the words at +2, +4, +6: renderer +147564..+147572 (floats) and +147676..+147680 (words).
- I: angles: the event view state value 4 is the word at +147676.
- V: instruction length 8 bytes.

## State touched

- Calls: [Camera_SetAngles](Camera_SetAngles.md)

## Notes

Name is ours (was sub_14031AED8).

## Open questions

None recorded.
