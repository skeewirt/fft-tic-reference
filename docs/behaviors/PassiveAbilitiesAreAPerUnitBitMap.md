# PassiveAbilitiesAreAPerUnitBitMap

- **Kind:** observed behaviour
- **Scope:** engine (battle unit record)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_SetAbilityBit](../functions/Unit_SetAbilityBit.md), [Unit_BuildAbilityBits](../functions/Unit_BuildAbilityBits.md), [UnitWork_BuildFromSave](../functions/UnitWork_BuildFromSave.md), [UnitWork_BuildPreview](../functions/UnitWork_BuildPreview.md), [Unit_BuildFromRecord](../functions/Unit_BuildFromRecord.md), [Unit_ApplyEquipAbilities](../functions/Unit_ApplyEquipAbilities.md), [Unit_ApplyMoveJumpBonuses](../functions/Unit_ApplyMoveJumpBonuses.md), [Unit_ListBattleCommands](../functions/Unit_ListBattleCommands.md), [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md), [PartyUnit_WriteBackToSave](../functions/PartyUnit_WriteBackToSave.md), [Party_WriteBackAll](../functions/Party_WriteBackAll.md), [Battle_RestoreCapture](../functions/Battle_RestoreCapture.md), [EquipAbilityList_FillEntry](../functions/EquipAbilityList_FillEntry.md), [UnitWorkRecord.passive_bits](../structs/UnitWorkRecord.md#passive_bits), [UnitWorkRecord.innate_words](../structs/UnitWorkRecord.md#innate_words), [UnitWorkRecord.equipped_reaction](../structs/UnitWorkRecord.md#equipped_reaction), [UnitWorkRecord.equipped_support](../structs/UnitWorkRecord.md#equipped_support), [UnitWorkRecord.equipped_movement](../structs/UnitWorkRecord.md#equipped_movement)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle unit's reactions, supports and movement abilities are kept as an 88-bit map (ids 422..509) in bytes +0x94..+0x9E of its record, rebuilt from the innate ability words and the three equipped words; the game's tests of a passive are bit tests on that map.

## Behavior

- V: Unit_SetAbilityBit(unit, id) ignores an id outside 422..509; otherwise it sets bit 0x80 >> (index & 7) of byte +0x94 + (index >> 3) with index = id - 422, and an id below 454 also becomes the unit's equipped reaction word (+0x14).
- V: Unit_BuildAbilityBits clears the 11 bytes, then sets the bit of each of the four innate words (+0x0A..+0x10) and of the equipped reaction (+0x14), support (+0x16) and movement (+0x18): seven calls, in that order.
- V: callers of the rebuild are the unit build and reload paths (UnitWork_BuildFromSave, Unit_BuildFromRecord, Unit_ReloadFromJobRow, Unit_ReloadFromJobRowEx, UnitWork_BuildPreview); Reaction_PreviewOnHit calls Unit_SetAbilityBit directly.
- V: the last three bytes of the map (+0x9C, +0x9D, +0x9E: the movement ids 486..509) are the bytes the move range builder reads as movement flags (see the UnitWorkRecord members move_flags_c, move_flags_d, move_flags).
- V: byte +0x99 bit 0x80 is the map's bit for id 462 and is the bit that halves an action's MP cost (BattleAct_CheckUseAndPayMp, sub_14030B1A0); +0x99 bit 0x40 (id 463) is the JP Boost test of the JP award (BattleActionJpFormulaAndSpillover).
- I: that 462 is the Halve MP support and 463 JP Boost: by their effects only; the names were not read from the text table.
- V: the after-damage chain tests +0x94 bits 0x80, 0x40, 0x20, 0x02 and +0x95 bits 0x40, 0x20, 0x10, 0x08 and +0x96 bits 0x40, 0x10; see AfterDamageReactionChain.
- V: its callers are UnitWork_BuildFromSave, Unit_BuildFromRecord, UnitWork_BuildPreview, Unit_ReloadFromJobRow and Unit_ReloadFromJobRowEx. The first three then call Unit_ComputeStats, Unit_ApplyEquipAbilities (the eight equip supports of +0x98 widen the equipable classes) and sub_1402760E8 (Unit_ApplyMoveJumpBonuses: +1, +2, +3 Move and Jump for each of the six bits of +0x9C, added independently); the two reloads call Unit_ApplyMoveJumpBonuses, Unit_ApplyEquipment and Unit_ApplyEquipAbilities.
- V: the battle command list adds Evasive Stance and Reequip from +0x9B bits 0x40 and 0x20 (Unit_ListBattleCommands); the formulas, the JP and EXP awards, the steal gate, the range builder and the reactions test single bits of the map (a byte census of +0x94..+0x9E in IDA).
- I: nothing else reads the three words for an effect: two static scans (functions holding a passive id as an immediate and reading a word at +0x14 / +0x16 / +0x18; table-addressed reads of the unit table's +0x14..+0x19) found only the AI's Evasive Stance test (record AiEvasiveStanceReadsTheSupportWord) and the status panel's display of +0x14 (Battle_UnitStatusFillAlt, sub_1402DF374).
- V: one bit read is a chain, not a set: Reaction_PickOnHit rolls only the first reaction bit set in a fixed order, so a unit with several reaction bits rolls one reaction per hit.
- V: the party menus' records (g_PartyUnits, 640 bytes) keep the five ability words at +0x5E + 2 * slot (job command, second command, reaction, support, movement); PartyUnit_SetAbilityWord stores one and calls Party_WriteBackAll; PartyUnit_WriteBackToSave copies the words into the save record (+7 second command, +8..+13 reaction, support, movement), builds a unit work record from it with UnitWork_BuildFromSaveIndex and copies the derived values back (PartyUnit_FillFromWork).
- V: the save-record builds write the record's index into the unit's +2 (UnitWork_BuildFromSave's third argument: the index from UnitWork_BuildFromSaveIndex, or the record's own +1 from its other two callers; UnitWork_BuildPreview writes the index itself).
- V: the menu previews of a change build the unit with the new job, items or ability words put in first (UnitWork_BuildPreview through PartyUnit_BuildPreviewStats).
- V: a battle resumed from its capture (a mid-battle autosave, a Retry) gets the 21 unit records back from Battle_RestoreCapture as copied, bits included, without a rebuild.
- V: in the Equip & Abilities lists, EquipAbilityList_FillEntry marks an entry equipped (row +176) when it equals the one word the open slot holds.
- V (tested limit, seen live 2026-12-10): with the bits of 454, 463, 464, 486, 487 and 489 written right after each Unit_BuildAbilityBits call of a unit whose support and movement words were empty, its build gave Move 5 -> 8 (the +1 and +2 bits both counted), Jump 3 -> 4 and the heavy armour classes; the Status screen showed Move 8 / Jump 4 and the body armour list offered an armour; in a random battle its battle record had the same Move, Jump and bits.
- ? (2026-12-10): a live census of the three words in battle is still owed: a live census (watch on +0x14..+0x1B in battle) to confirm that no reader outside the byte tests uses the three words; the static scans covered the readers that hold an ability id as an immediate and the table-addressed reads of the unit table.

## Notes

Offsets are those of the 512-byte battle unit record (table at 0x141853CE0).

## Open questions

? whether unused passive rows (443, 481, 484, 485) have a reader anywhere (not searched exhaustively).
