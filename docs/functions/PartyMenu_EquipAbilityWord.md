# PartyMenu_EquipAbilityWord

- **Address:** `0x140333338`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int PartyMenu_EquipAbilityWord(uint8_t slot, int word, char any, char refresh)`
- **Callers:** sub_1403333F0, sub_1403358FC
- **Callees:** PartyUnit_SetAbilityWord, JobScreen_RefreshAfterChange, sub_1403369F8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Equips one ability list word into an ability slot of the selected party unit (the Equip & Abilities lists and the combat sets): it checks the word's list flags, then stores the plain id through PartyUnit_SetAbilityWord.

## Behavior

- V: the unit is g_SelectedUnitIndex; the slot's current word is g_PartyUnits[unit] +0x5E + 2 * slot.
- V: a word of 0 (unequip) is accepted only when the slot holds something; otherwise, and for a word with bit 0x4000, or without bit 0x1000 when `any` is 0, it sets byte_140D407BE = 5 and returns 0.
- V: a word with bit 0x800 returns 0 with nothing done (the flags 0x4000 and 0x800 are tested by bit number, 14 and 11, so those constants do not appear; 0x1000 is a mask).
- V: otherwise it calls PartyUnit_SetAbilityWord(unit, slot, word & 0x3FF, 0); on 1 it runs JobScreen_RefreshAfterChange when `refresh` is set, then sub_1403369F8(the stored id, the slot's previous word); any other answer sets byte_140D407BE = 5. It returns that answer.
- V: sub_1403333F0 (a combat set) sets bit 0x1000 in the stored set word before passing it.

## State touched

- Calls: [PartyUnit_SetAbilityWord](PartyUnit_SetAbilityWord.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md)

## Referenced by

- Called by: [CombatSet_Apply](CombatSet_Apply.md)
- Observed behaviours: [AbilityListWordsCarryFlags](../behaviors/AbilityListWordsCarryFlags.md), [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Was sub_140333338 (hand-written sheet replaced). Whole function read (181 bytes). I: byte_140D407BE is the menu's feedback code (5 the refusal); bit 0x1000 marks a learned entry, 0x800 one already equipped, 0x4000 a greyed one.

## Open questions

None recorded.
