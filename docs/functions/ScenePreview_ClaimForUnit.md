# ScenePreview_ClaimForUnit

- **Address:** `0x1402731E8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t ScenePreview_ClaimForUnit(int16_t key)`
- **Callers:** EventScript_Run (opcode 0x44 at 0x14023C80A, opcode 0x45 at 0x14023CA9F, a staging sequence at 0x14023B208..0x14023B2ED); Battle_TurnStep, EventSubScript_RunTask, EventUnitBlock_RunTask and sub_140269DC4.
- **Callees:** SceneObject_FindBySlot (unit lookup), BattleUnit_RevealOnField

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

For one unit: sets its state words at +0x0E and +0x1F8 to 1, which makes the unit drawn, and puts its battle record on the field. The body of opcode 0x44; opcode 0x45 calls it for a unit that already has a scene unit when its operand 3 is 0.

## Behavior

- V: calls SceneObject_FindBySlot(key). If there is no unit node it returns 0.
- V: sets the words at node+0x0E and node+0x1F8 to 1.
- V: reads the node's sub-record pointer at +0x148. When it is nonzero, it reads the byte at sub-record +0x1BC (the preview index) and calls BattleUnit_RevealOnField with that index.
- V: returns 1 when the node exists.
- V: BattleUnit_RevealOnField(index) puts the battle unit record on the field when it is off it (detail on its sheet); so this turns a unit that is already drawn but not placed (an entry built with presence 0xC0) into a unit on the field.
- V (seen live 2026-12-08, a random battle): a unit put on the field by opcode 0x45 with operand 3 = 1 (an entry built off the field, no scene unit before) stood undrawn, its marker only, with both words 0; writing 1 to both drew it at once, and opcode 0x44 run on another such unit after WaitForEffectPending drew it.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [BattleUnit_RevealOnField](BattleUnit_RevealOnField.md)

## Referenced by

- Called by: [Battle_TurnStep](Battle_TurnStep.md), [EventSubScript_RunTask](EventSubScript_RunTask.md), [EventUnitBlock_RunTask](EventUnitBlock_RunTask.md)
- Called by event opcodes: [0x44](../opcodes/README.md), [0x45](../opcodes/README.md)
- Observed behaviours: [BattleUnitsAreFixedAtLoadAndRevealedLater](../behaviors/BattleUnitsAreFixedAtLoadAndRevealedLater.md)

## Notes

Which of the two words gates the drawing was not separated (both were written). Cross-check note: 0x44 and 0x45 are the opcode numbers of its callers and 0xC0 is an entry presence value (Battle_PlaceEntryUnits), none a constant of this body.

## Open questions

What word_14114B0B4 and byte_140D405A2 hold. The release path: one EventScript_Run case (at 0x14023BFA0) writes 0xFF to the record slot byte and a register value to +0x1B5; which opcode owns it is not confirmed.
