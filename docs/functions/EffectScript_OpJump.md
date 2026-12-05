# EffectScript_OpJump

- **Address:** `0x14031AB00`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJump(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x01)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x01: jumps to an offset.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: offset = the word at instruction +2; returns 1.
- V: instruction length 4 bytes.

## Notes

Name is ours (was sub_14031AB00).

## Open questions

None recorded.
