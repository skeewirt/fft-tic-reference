# EffectScript_OpSetCameraVecA

- **Address:** `0x14031B048`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSetCameraVecA(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x0E)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x0E: sets a third camera vector.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: renderer +147548..+147556 (floats) and +147660..+147668 (ints) = the words at +2, +4, +6 (not shifted).
- V: instruction length 8 bytes.

## Notes

Name is ours (was sub_14031B048).

## Open questions

None recorded.
