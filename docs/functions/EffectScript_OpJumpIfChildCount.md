# EffectScript_OpJumpIfChildCount

- **Address:** `0x14031B364`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpIfChildCount(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x19)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x19: jumps when the number of used child slots equals a value.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: counts the non-zero words of the four child slots (ctx +16); when the count equals the word at +2 the offset becomes the word at +4.
- V: instruction length 6 bytes.

## Notes

Name is ours (was sub_14031B364).

## Open questions

None recorded.
