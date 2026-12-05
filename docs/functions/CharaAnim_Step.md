# CharaAnim_Step

- **Address:** `0x1400CC994`
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Prototype:** `char CharaAnim_Step(CharaAnimState *a)`
- **Callers:** CharaSlot_SetParams (tail jump), sub_1400D4CB0, itself (recursion on a command that needs a second step)
- **Callees:** sub_1400CC6C0, sub_1400CD22C, itself

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances the slot's animation by one step of its CharAnimSeq table and, for a frame command, makes sure its atlas texture is loaded (CharaRender_LoadCheck).

## Behavior

- V: reads the next step (opcode, operand, delay) with CharaAnim_ReadStep (state +64 = opcode, +68 = operand); opcode -1 skips to the next step at once; opcode 1 shows the frame = the operand (state +20) with the frame cache check (44-byte entries at renderer+47152) and keeps the row's delay; 118 adds the signed operand to the word state +38; 144 restarts at step 0; 149 / 150 / 153 / 154 add +1 / +2 / -1 / -2 to the word +38; every other value (0, 148, 152, 102 ...) is a no-op step.
- V: every step but opcode 1 replaces the delay (state +72) with the float bits 0x800000 (about 1.2e-38, no wait).
- I: the word at state +38 is the x offset (the reader was not followed).

## State touched

- Reads: [g_CharaRenderer](../globals/g_CharaRenderer.md), [g_TextureTable](../globals/g_TextureTable.md)

## Referenced by

- Called by: [CharaRenderer_Update](CharaRenderer_Update.md), [CharaSlot_SetParams](CharaSlot_SetParams.md)
- Observed behaviours: [UnitMovementAnimationTables](../behaviors/UnitMovementAnimationTables.md)
- Resolves registries: [CharAnimStepOpcodes](../registries/CharAnimStepOpcodes.md)

## Notes

V: the steps come from the CharAnimSeq tables (nxd, one table per shape class; see CharaAnim_ReadStep), not from classic SEQ bytecode: the earlier statement that the renderer runs the classic SEQ bytecode was wrong for these movement animations. Record: CharAnimStateFields.

## Open questions

? opcodes other than -1, 1, 118, 144, 149, 150, 153, 154 are no-ops here; what the table rows with them mean (if anything) is open.
