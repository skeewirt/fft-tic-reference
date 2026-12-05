# EffectScript_OpSetCameraPos

- **Address:** `0x14031AD24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpSetCameraPos(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x08)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x08: sets the camera position vector.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: while the game is paused (pause manager flag 8) or stepping (dword_1407B0758 flag 2) it only advances the offset.
- V: g_CharaRenderer +147596..+147604 (floats) and +147700..+147708 (ints) = the words at +2, +4, +6 shifted left by 12.
- I: the vector the event view state 26..28 reads as the view position (records_event_variables).
- V: instruction length 8 bytes.

## Notes

Name is ours (was sub_14031AD24).

## Open questions

None recorded.
