# EffectScript_OpSubCounter

- **Address:** `0x14031B670`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSubCounter(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x23)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x23: subtracts a value from a counter.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: the counter n = (instruction byte 1) >> 6, one of four words at ctx +24; counter - the word at +2.
- V: instruction length 4 bytes.

## Notes

Name is ours (was sub_14031B670).

## Open questions

None recorded.
