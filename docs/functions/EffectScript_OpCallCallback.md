# EffectScript_OpCallCallback

- **Address:** `0x14031AC98`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpCallCallback(struct EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (through the opcode handler table)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode: runs one effect callback at once.

## Behavior

- V: unless paused or stepping, takes the callback from the effect callback table (0x1406759C0) by the signed word at instruction offset + 2, keeps it in the context (+288) and calls it with (context index = unsigned word at ctx +2, slot = (byte at +1 >> 2) and 0x3F, emitter = 0, frame = 0).
- V: the instruction is 4 bytes: word 0 = opcode 0x07 or (slot << 10), word 1 = callback index; the slot field is passed to the callback as its slot argument.
- V: always advances the instruction offset by 4 and returns 1.

## Referenced by

- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md)
- Resolves registries: [EffectCallbacks](../registries/EffectCallbacks.md)

## Notes

Name is ours.

## Open questions

None recorded.
