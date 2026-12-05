# EffectScript_OpKillChild

- **Address:** `0x14031ABAC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpKillChild(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x03)
- **Callees:** EffectScriptCtx_Free

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x03: ends the child script held in a child slot.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: slot = (byte 1 >> 4) & 3; a non-zero handle is freed with EffectScriptCtx_Free.
- V: instruction length 2 bytes.

## State touched

- Calls: [EffectScriptCtx_Free](EffectScriptCtx_Free.md)

## Notes

Name is ours (was sub_14031ABAC).

## Open questions

None recorded.
