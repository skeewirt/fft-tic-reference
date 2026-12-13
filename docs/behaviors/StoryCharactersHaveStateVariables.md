# StoryCharactersHaveStateVariables

- **Kind:** observed behaviour
- **Scope:** engine (party membership of story characters)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Party_WriteCharacterStateVar](../functions/Party_WriteCharacterStateVar.md), [Party_MarkCharacterGone](../functions/Party_MarkCharacterGone.md), [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md), [Battle_InitScene](../functions/Battle_InitScene.md), [AfterBattle_ListLeavingUnits](../functions/AfterBattle_ListLeavingUnits.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Twelve story characters have a scene variable of their own (974..1013) that the game writes when the character leaves or comes back: 12 dismissed or refused, 13 left with low Brave, 14 left with high Faith, 15 lost in battle, 1 joined again. Two tables map character bytes to these variables, and both give the same variable to two different bytes of one character: the game knows a story character under more than one byte.

## Behavior

- V: tbl_CharacterStateVars (read by Party_WriteCharacterStateVar) gives the variables 975 (byte 13), 984 (15 and 72), 994 (22), 989 (26), 974 (30), 982 (31), 985 (33), 988 (41), 1005 (42) and 1006 (50); 162 and 163 are coded apart as 1013 and 1012.
- V: the dismiss table tbl_AbilityEventPairs (read by JobChange_PreviewScreenStep) gives the same variables to 30 and 52 (974), 13 (975), 31 (982), 15 and 72 (984), 41 (988), 26 (989), 22 and 34 (994), 33 (985), 42 (1005), 50 (1006), 163 (1012), 162 (1013); dismissing a unit writes 12 into the variable of every pair with its byte, except a byte 15 or 72 unit while two party units hold 15 or 72.
- V: the join screen (Battle_InitScene, a unit taken with Recruit) codes a compare chain of its own: 13 -> 975, 15 and 72 -> 984, 18 and 26 -> 989, 22 and 34 -> 994, 25 and 41 -> 988, 30 and 52 -> 974, 31 -> 982, 42 and 47 -> 1005, 50 -> 1006; it writes 1 when the variable reads 12..15. Refuse writes 12 through Party_MarkCharacterGone.
- V: AfterBattle_ListLeavingUnits writes 13 (Brave below 6) or 14 (Faith above 94) for a byte below 0x80 or 162 / 163; AfterBattle_StoreUnits writes 15 when a unit of the party is lost (its +437 is 0x80 or 0xFF, it is not the leader and not a chest).
- V: Party_MarkCharacterGone writes for 15 or 72 only when no other save record still holds 15 or 72.
- M (stock entry files): of the pairs that share a variable, one byte carries the guest bit 0x01 in the battles and is removed by event opcode 0x7A (34, 52, 25, 72), the other is the one the state table lists (22, 30, 41, 15); the Holy Knight job is under bytes 5, 30 and 52, the Machinist under 22, 34 and 43.
- I: a story character's guest version and party version use different character bytes; the game ties them together only through these tables, not through the byte.
- I: a unit whose byte is 0x80 or 0x81 has no state variable: nothing is written when it leaves, refuses or rejoins.

## Open questions

? the readers of the variables 974..1013 (story scripts were not walked for them); ? byte 33 is in the dismiss and state tables but not in the join chain.
