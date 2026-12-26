# AfterBattle_ListLeavingUnits

- **Address:** `0x1402C5D68`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int AfterBattle_ListLeavingUnits(void)`
- **Callers:** sub_1402C72B8
- **Callees:** ScenePreview_FindEntry, sub_1402CBC30, Party_MarkCharacterGone

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

At the end of a battle lists the party units whose Brave fell below 6 or whose Faith rose above 94, with the message each one says, and marks a story character's state variable as gone.

## Behavior

- V: the same unit filter as AfterBattle_ListBraveFaithWarnings (own event unit, a save record below 50, a non-zero event number, neither the character byte nor the event number 1..3).
- V: Brave (+42) below 6 lists the unit with kind 0; else Faith (+44) above 94 lists it with kind 1.
- V: a character byte below 0x80 gives the message 4120 + row (Brave) or 4194 + row (Faith) from tbl_CharacterMessageRows and calls Party_MarkCharacterGone with 13 (Brave) or 14 (Faith); bytes 162 and 163 take sub_1402CBC30(byte, 2 or 3) and the same call; any other byte gives 4 x (byte + 384 or + 896) for Brave and 4 x (byte + 387 or + 899) for Faith by the language branch, plus the slot's low two bits, and no state variable is written.
- V (seen live 2026-12-13): a party unit whose Brave bytes (+42, +43) were set to 3 before a battle was won was listed and left the party on the Desertion page (AfterBattle_ShowLeavingUnits).
- I: these are the units that leave the party after the battle (low Brave or high Faith).
- V (2026-12-26): it takes a unit's event number (+401) and looks the record up again by it: of two units with the same number only the first is ever found, so the second is passed over.

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [Party_MarkCharacterGone](Party_MarkCharacterGone.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [tbl_CharacterMessageRows](../globals/tbl_CharacterMessageRows.md)

## Referenced by

- Called by: [AfterBattle_ShowLeavingUnits](AfterBattle_ShowLeavingUnits.md)
- Observed behaviours: [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md)

## Notes

The name is ours (the database label was sub_1402C5D68). Read in the decompilation.

## Open questions

None recorded.
