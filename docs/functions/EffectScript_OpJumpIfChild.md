# EffectScript_OpJumpIfChild

- **Address:** `0x14031B3D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpIfChild(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x1A)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x1A: jumps when a child slot holds a script.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: slot = byte 1 >> 4; when its word (ctx +16) is non-zero the offset becomes the word at +2.
- V: instruction length 4 bytes.

## Notes

Name is ours (was sub_14031B3D4).

## Open questions

None recorded.
