# EffectScript_OpReset

- **Address:** `0x14031D584`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpReset(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x2A)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x2A: clears the emitter track state and the frame counter.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: unless paused, zeroes three arrays of 13 words (ctx +46, +72, +98) and the frame counter +44; also +42 unless bit 0 of ctx +308 is set, then clears that bit.
- V: instruction length 2 bytes.

## Notes

Name is ours (was sub_14031D584).

## Open questions

None recorded.
