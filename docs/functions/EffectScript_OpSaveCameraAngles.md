# EffectScript_OpSaveCameraAngles

- **Address:** `0x14031AF58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSaveCameraAngles(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x0C)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x0C: saves the camera angle vector.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: copies renderer +147564..+147572 to +147628..+147636.
- V: instruction length 2 bytes.

## Notes

Name is ours (was sub_14031AF58).

## Open questions

None recorded.
