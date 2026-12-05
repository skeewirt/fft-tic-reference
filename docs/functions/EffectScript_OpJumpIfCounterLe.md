# EffectScript_OpJumpIfCounterLe

- **Address:** `0x14031B270`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpIfCounterLe(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x14)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x14: jumps when a counter is at most a value.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: the counter n = (instruction byte 1) >> 6, one of four words at ctx +24; when it is not above the word at +2 the offset becomes the word at +4.
- V: instruction length 6 bytes.

## Notes

Name is ours (was sub_14031B270).

## Open questions

None recorded.
