# EffectScript_OpSpawnChild

- **Address:** `0x14031AB18`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSpawnChild(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x02)
- **Callees:** EffectScriptCtx_Alloc

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x02: starts a child script at an offset of the same script and keeps its handle in a child slot.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: EffectScriptCtx_Alloc(script base, the word at +2, word_141D330D4) takes a free context; its handle goes to child slot (byte 1 >> 4) & 0xF when below 4 (ctx +16, four words), and byte_140D40902 = 1.
- V: instruction length 4 bytes.

## State touched

- Calls: [EffectScriptCtx_Alloc](EffectScriptCtx_Alloc.md)

## Notes

Name is ours (was sub_14031AB18).

## Open questions

None recorded.
