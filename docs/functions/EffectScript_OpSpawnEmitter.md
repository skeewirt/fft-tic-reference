# EffectScript_OpSpawnEmitter

- **Address:** `0x14031B964`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSpawnEmitter(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x26)
- **Callees:** EffectEmitter_Spawn

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x26: spawns one of the effect's emitters.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: EffectEmitter_Spawn(ctx +2, ctx +36, (instruction word >> 10) & 0xF, 0): the emitter index is in bits 10..13 of the instruction word.
- V: instruction length 2 bytes.

## State touched

- Calls: [EffectEmitter_Spawn](EffectEmitter_Spawn.md)

## Notes

Name is ours (was sub_14031B964).

## Open questions

None recorded.
