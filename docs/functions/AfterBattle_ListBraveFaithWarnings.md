# AfterBattle_ListBraveFaithWarnings

- **Address:** `0x1402C59C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int AfterBattle_ListBraveFaithWarnings(void)`
- **Callers:** sub_1402C6514
- **Callees:** ScenePreview_FindEntry, sub_1402CBC30

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

At the end of a battle moves every party unit's Brave and Faith a quarter of the way toward their battle values and lists the units whose new Brave or Faith is near a limit, with the message each one says.

## Behavior

- V: for each of the 21 battle units that is its own event unit (ScenePreview_FindEntry of its +401 gives back the same slot), has a save record (+2 not 0xFF) and a non-zero event number: the bytes +42 / +44 (Brave / Faith) move by a quarter (250 / 1000) of the distance to +43 / +45 and both bytes of each pair take the new value.
- V: units of save record 50 or above (guests) and units whose character byte or event number is 1..3 (the leader) are not listed.
- V: a new Brave of 6..15 lists a Brave warning and a new Faith of 85..94 a Faith warning (the list dword_14376CD40, count dword_14376CC68; the kind word in dword_14376CE10, 0 Brave, 1 Faith).
- V: the message of the entry: a character byte below 0x80 is looked up in tbl_CharacterMessageRows and gives 2072 + row (Brave) or 2146 + row (Faith); a byte in no row gives row 0; in one language branch row 71 becomes 72. Bytes 162 and 163 take sub_1402CBC30(byte, 0 or 1). Any other byte (0x80 and above) gives 4 x (byte + 384) or 4 x (byte + 387), plus the slot's low two bits.
- V: returns the number of entries added.
- V (2026-12-26): it takes a unit's event number (+401) and looks the record up again by it: of two units with the same number only the first is ever found, so the second is passed over.

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [tbl_CharacterMessageRows](../globals/tbl_CharacterMessageRows.md)

## Referenced by

- Called by: [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md)
- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md)

## Notes

The name is ours (the database label was sub_1402C59C4). Read in the decompilation.

## Open questions

? what sub_1402C6514 does with the messages (shows them in turn, I).
