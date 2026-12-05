# EffectScript_OpSaveCameraVecA

- **Address:** `0x14031B108`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSaveCameraVecA(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x0F)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x0F: saves the third camera vector.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: copies renderer +147548..+147556 to +147612..+147620.
- V: instruction length 2 bytes.

## Notes

Name is ours (was sub_14031B108).

## Open questions

None recorded.
