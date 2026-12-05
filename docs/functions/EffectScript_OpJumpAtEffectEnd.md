# EffectScript_OpJumpAtEffectEnd

- **Address:** `0x14031B474`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpAtEffectEnd(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x1D)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x1D: jumps once the frame counter has reached the effect's length.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the frame counter (ctx +44) is below the length word (g_EffectTimelineTracks +2) it goes on; otherwise the offset becomes the word at +2.
- V: instruction length 4 bytes.

## Referenced by

- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031B474).

## Open questions

None recorded.
