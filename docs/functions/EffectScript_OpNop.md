# EffectScript_OpNop

- **Address:** `0x14031AC24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpNop(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x05, 0x2C, 0x2D)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcodes 0x05, 0x2C and 0x2D: do nothing.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: the whole body advances the offset by 2.
- V: instruction length 2 bytes.

## Notes

Name is ours (was sub_14031AC24).

## Open questions

None recorded.
