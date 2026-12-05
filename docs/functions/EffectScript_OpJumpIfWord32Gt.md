# EffectScript_OpJumpIfWord32Gt

- **Address:** `0x14031B30C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpIfWord32Gt(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x17)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x17: jumps when the context word +32 is above a value.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: when ctx +32 is above the word at +2 the offset becomes the word at +4.
- V: instruction length 6 bytes.

## Notes

Name is ours (was sub_14031B30C).

## Open questions

None recorded.
