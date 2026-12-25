# EffectScript_OpSetCallback

- **Address:** `0x14031AC30`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSetCallback(struct EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (through the opcode handler table)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode: attaches one of the effect callbacks to a live callback slot.

## Behavior

- V: unless the game is paused or stepping, stores the callback pointer chosen by the signed word at instruction offset + 2 (the effect callback table at 0x1406759C0) into slot ((byte at +1) >> 2) and 0x3F (= (first word >> 10) and 0x3F) of the global slot array qword_1411A37E8.
- V: the instruction is 4 bytes: word 0 = opcode 0x06 or (slot << 10), word 1 = callback index (0..197). The global slot pointer is copied into a context callback slot by EffectScript_StartTimelinePhase / EffectScript_StartTargetPhase when a timeline phase word with bits 0..2 = slot + 1 starts.
- V: always advances the instruction offset by 4 and returns 1 (go on with the next opcode).

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)
- Resolves registries: [EffectCallbacks](../registries/EffectCallbacks.md)

## Notes

Name is ours.

## Open questions

None recorded.
