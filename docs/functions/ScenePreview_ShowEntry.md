# ScenePreview_ShowEntry

- **Address:** `0x14027313C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t ScenePreview_ShowEntry(int slot, int flag)`
- **Callers:** EventScript_Run (opcode 0x45, at 0x14023C3F9, 0x14023C4F9 and 0x14023CA88); EventUnitBlock_RunTask (at 0x140235E65).
- **Callees:** BattleUnit_RevealOnField, LookQueue_Add (queues one draw entry)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the preview-table entry for a slot: clears the preview globals, claims the entry and queues a draw entry built from the record's fields. Used by opcode 0x45.

## Behavior

- V: clears dword_141856720, the qword at xmmword_140CE3240, the dword at +8 of that global and qword_140CE3250.
- V: when slot is 0 to 20 it uses the record g_PreviewUnitTable + slot*512; otherwise the record pointer is null.
- V: calls BattleUnit_RevealOnField(slot): the preview table is the battle unit table, so a parked entry record (slot byte 0xFF, on-field byte 0) is put on the field.
- V: calls sub_1403041A4 with the record's byte +79, byte +80, byte +81 bit 7, byte +81 low nibble, the word from +399 (0x18F) as the fifth argument, the word from +400 (0x190) as the sixth, 255 as the seventh, the record pointer as the eighth and flag as the ninth.
- V: returns 1.
- V: CharaPalette_ReloadForShape works through the queued entries, three passes each, a step a frame. A second call before it is through empties the queue under it: the first unit stays on the field without a scene object (SceneObject_FindByUnitIndex answers 0) and its balloons have no portrait and no pointer (seen live). EventUnitBlock_RunTask waits for the word 0x140D407D0 after each unit of its block; two blocks run beside each other.

## State touched

- Calls: [BattleUnit_RevealOnField](BattleUnit_RevealOnField.md), [LookQueue_Add](LookQueue_Add.md)

## Referenced by

- Called by: [EventUnitBlock_RunTask](EventUnitBlock_RunTask.md)
- Called by event opcodes: [0x45](../opcodes/README.md)
- Observed behaviours: [BattleUnitsAreFixedAtLoadAndRevealedLater](../behaviors/BattleUnitsAreFixedAtLoadAndRevealedLater.md)

## Notes

sub_1403041A4 appends an 8-dword entry to the list at dword_141856720 (the count is its first dword, the limit is 16). A fifth argument of 170 or more sets the high word of that entry's second field to 1.

## Open questions

What the record bytes +79, +80 and +81 mean, and what the flag argument selects.
