# PreviewUnit_CommandCardKind

- **Address:** `0x1400FBB0C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int8_t PreviewUnit_CommandCardKind(unsigned int slot, int set)`
- **Callers:** sub_14022CBE4, EventMenu_NodeListTask
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Which help card a command row of the battle menu gets: 5 when the set is the unit's job command, 6 when it is its second command, 0 otherwise (-1 for a slot past 20).

## Behavior

- V: the unit is g_PreviewUnitTable + 0x200 x slot (slot <= 20, else -1); it compares the set with the record's +0x12 (5) and +0x13 (6) (the record is the slot shifted left by 9 plus the table); no other byte is read.
- V: both callers (sub_14022CBE4 and its twin EventMenu_NodeListTask, the battle menu window tasks) ask it for the row under the cursor, the set being the row's name token in the command screen (addon + 164 + 8 x row) less 0xB000 (the callers subtract 45056), read only for rows 0..3.
- V: the callers fill the command card (CommandCard_Init, CommandCard_Fill, BattleMenuWindows_ShowCommandCard) for set 1 (Attack) and for an answer of 5 or 6 (Geomancy, set 17, takes the tile ability card instead); with any other answer only sets 2 and 3 get a card (a fixed ability each, AbilityRow_FillFixedOrTerrain and sub_140101888), and any other set gets none: the panel keeps what it showed before.

## Notes

Name is ours (was sub_1400FBB0C). 5 and 6 are read the same way by CommandCard_Fill.

## Open questions

None recorded.
