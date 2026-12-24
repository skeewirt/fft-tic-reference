# SettlementConditionOpcodes

- **Kind:** registry
- **Area:** [Event system](../areas/event-system.md)
- **Resolved by:** [SettlementEvent_EvaluateConditions](../functions/SettlementEvent_EvaluateConditions.md), [WorldMap_RunSettlementActions](../functions/WorldMap_RunSettlementActions.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 44 opcodes of the settlement condition words (the EnhancedWorldEvent condition column): each is a test (it can fail the entry), an action (it sets result bits that the caller asking for them acts on), or a skip that only steps over its argument words. The handler table tbl_EventSettlementConditionHandlers (0x140684E90) has 44 entries; SettlementEvent_EvaluateConditions stops at the first word of 44 or more.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="nop"></a>0 | `Nop` |  | V | No handler work (the shared empty function); no argument words. |
| <a id="varnotequal"></a>1 | `VarNotEqual` |  | V | Test, 2 words: EventVar_Read(word 0) != word 1 fails the entry (SettlementCond_VarNotEqual). |
| <a id="varatleast"></a>2 | `VarAtLeast` |  | V | Test, 2 words: fails when EventVar_Read(word 0) < word 1 (SettlementCond_VarAtLeast). |
| <a id="varatmost"></a>3 | `VarAtMost` |  | V | Test, 2 words: fails when EventVar_Read(word 0) > word 1 (SettlementCond_VarAtMost). |
| <a id="partyhascharacter"></a>4 | `PartyHasCharacter` |  | V | Test: fails unless a used save record holds the character (SettlementCond_PartyHasCharacter). |
| <a id="skip2_5"></a>5 | `Skip2_5` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_6"></a>6 | `Skip2_6` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_7"></a>7 | `Skip2_7` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_8"></a>8 | `Skip2_8` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_9"></a>9 | `Skip2_9` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_10"></a>10 | `Skip2_10` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip2_11"></a>11 | `Skip2_11` |  | V | Skip, 2 words: steps over its arguments and tests nothing (SettlementCond_Skip2). |
| <a id="skip1_12"></a>12 | `Skip1_12` |  | V | Skip, 1 word (SettlementCond_Skip1). |
| <a id="skip1_13"></a>13 | `Skip1_13` |  | V | Skip, 1 word (SettlementCond_Skip1). |
| <a id="gilatleast"></a>14 | `GilAtLeast` |  | V | Test, 1 word: fails when the gil (event variable 44) < 10 x word 0 (SettlementCond_GilAtLeast). |
| <a id="gilatmost"></a>15 | `GilAtMost` |  | V | Test, 1 word: fails when the gil > 10 x word 0 (SettlementCond_GilAtMost). |
| <a id="dateatleast"></a>16 | `DateAtLeast` |  | V | Test, 2 words (month, day): fails when today (event variables 46 month, 47 day) is before that date (SettlementCond_DateAtLeast). |
| <a id="dateatmost"></a>17 | `DateAtMost` |  | V | Test, 2 words (month, day): fails when today is after that date (SettlementCond_DateAtMost). |
| <a id="var98atleast"></a>18 | `Var98AtLeast` |  | V | Test, 1 word: fails when event variable 98 < word 0 (SettlementCond_Var98AtLeast). |
| <a id="var98atmost"></a>19 | `Var98AtMost` |  | V | Test, 1 word: fails when event variable 98 > word 0 (SettlementCond_Var98AtMost). |
| <a id="skip1_20"></a>20 | `Skip1_20` |  | V | Skip, 1 word (SettlementCond_Skip1). |
| <a id="skip1_21"></a>21 | `Skip1_21` |  | V | Skip, 1 word (SettlementCond_Skip1). |
| <a id="nop22"></a>22 | `Nop22` |  | V | No handler work; no argument words (as 0). |
| <a id="skip3"></a>23 | `Skip3` |  | V | Skip, 3 words (SettlementCond_Skip3). |
| <a id="skip4"></a>24 | `Skip4` |  | V | Skip, 4 words (SettlementCond_Skip4). |
| <a id="startevent"></a>25 | `StartEvent` |  | V | Action, result bits 9: the event word 0 is started (SettlementAction_StartEvent). |
| <a id="storevarpairs"></a>26 | `StoreVarPairs` |  | V | Action, result bits 5 (+8 when its second word is 359 or 362), 8 words: four (value, argument) pairs into dword_140D493BC[0..3] / dword_140D493CC[0..3] (SettlementAction_StoreVarPairs). The mask-4 caller (WorldMap_ListArrivalChoices, from WorldWalk_RunTask) turns each non-zero value v into id v + 43007, keeping those whose event variable byte_140684FF0[v - 1] + 658 is 0 (at most 5). |
| <a id="skip2_27"></a>27 | `Skip2_27` |  | V | Skip, 2 words (SettlementCond_Skip2). |
| <a id="writevarnow"></a>28 | `WriteVarNow` |  | V | Effect, 2 words: EventVar_Write(word 0, word 1) at once, with no result bit, and the walk goes on (SettlementAction_WriteVarNow). |
| <a id="showmessage"></a>29 | `ShowMessage` |  | V | Action, result bits 0x11, 1 word: the mask-16 caller (sub_14033F8C0, from WorldMap_InitLocations) shows the paged world-menu message word 0 + 22528 (sub_1403460C8) (SettlementAction_ShowMessage). |
| <a id="startmenubattle"></a>30 | `StartMenuBattle` |  | V | Action, result bits 0x21, 3 words: the mask-32 caller (sub_1403456D4, the old world menu's screen stack, after a town menu row other than 93..96 is picked) sets the continuous-battle flag, the next event from tbl_WorldmapSettlementEventPicks row word 0 (10 words a row: event, variable 53, then 8 entry keys of which one is drawn at random into variable 50), variable 52 = 1, variable 39 = word 1, and variable 104 = a random number below word 2 (SettlementAction_Op30). |
| <a id="writeeventvar"></a>31 | `WriteEventVar` |  | V | Action, result bits 0x41: event variable word 0 = word 1 (SettlementAction_Op31). |
| <a id="openroad"></a>32 | `OpenRoad` |  | V | Action, result bits 0x81: open the road between town and town_2. |
| <a id="closeroad"></a>33 | `CloseRoad` |  | V | Action, result bits 0x101: close the road between town and town_2. |
| <a id="openbase"></a>34 | `OpenBase` |  | V | Action, result bits 0x401: open a town's base screen. |
| <a id="openbasealt"></a>35 | `OpenBaseAlt` |  | V | Action, result bits 0x801: as 34 with the other flag. |
| <a id="movecursor"></a>36 | `MoveCursor` |  | V | Action, bit 0 (+0x200 when the map can move there): move the map cursor to a town. |
| <a id="ramzabraveatleast"></a>37 | `RamzaBraveAtLeast` |  | V | Test, 1 word: fails when byte +0x1E (start_brave) of Ramza's save record < word 0 (SettlementCond_RamzaBraveAtLeast). Ramza's record = the first used save record whose byte 0 is 1, 2 or 3 (SaveData_FindRamzaRecord). |
| <a id="ramzabraveatmost"></a>38 | `RamzaBraveAtMost` |  | V | Test, 1 word: fails when that byte > word 0 (SettlementCond_RamzaBraveAtMost). |
| <a id="ramzafaithatleast"></a>39 | `RamzaFaithAtLeast` |  | V | Test, 1 word: fails when byte +0x1F (start_faith) of Ramza's save record < word 0 (SettlementCond_RamzaFaithAtLeast). |
| <a id="ramzafaithatmost"></a>40 | `RamzaFaithAtMost` |  | V | Test, 1 word: fails when that byte > word 0 (SettlementCond_RamzaFaithAtMost). |
| <a id="situationmet"></a>41 | `SituationMet` |  | V | Test: fails unless UserSituation_IsMet(word 0). |
| <a id="townnotmarked"></a>42 | `TownNotMarked` |  | V | Test: fails when Town_IsMarked(word 0). |
| <a id="roadmarker"></a>43 | `RoadMarker` |  | V | Fails while the map agent is busy; else result bits 0x1001 with argument word 0. |

## Behavior

- V: the result bits are: 0x1 an action was reached, 0x2 a test failed, 0x4 the opcode 26 pairs, 0x8 start an event, 0x10 show a message, 0x20 start a battle from the menu, 0x40 write an event variable, 0x80 / 0x100 open / close a road, 0x200 move the cursor, 0x400 / 0x800 open a base screen, 0x1000 set the map agent's +3316.
- V: a caller passes a mask; after each handler, an entry with a failed test (value 2) or with an action outside the mask moves on to the next entry, an action inside the mask returns 1, and an entry whose words all run without a failure or an action ends the search with 0. Masks: 0x1F80 WorldMap_RunSettlementActions, 0x40 WorldWalk_RunTask and WorldMap_TravelOrStartEvent, 0x20 sub_1403456D4, 0x10 sub_14033F8C0, 0x8 sub_1401DF5B4 / WorldMap_TravelOrStartEvent / WorldMap_ScreenInput, 0x4 WorldMap_ListArrivalChoices, 8 + n WorldMap_GuideKeyForCursor.
- V: the evaluator copies each entry's words into g_SettlementConditionWords (256 words) by its own per-opcode rule before the handlers run, so the argument counts above are what the handlers step over, and the evaluator's copy rule decides which words are there.
- V: an opcode of 44 or more is copied by the generic rule (0x140343E50: the opcode, then as many words of the row's values array as its count says), like 25 or 31; only the dispatch (cmp at 0x140343FB1, `jnb` to the `return 0` at 0x140343F33) stops at it. The dispatch keeps its state in globals (word list qword_140D493B0, next index word_140D493B8 already past the opcode when a handler runs, result dword_140D493A0, action values dword_140D493BC[4] and arguments dword_140D493CC[4]) and calls each handler with no arguments, so a handler is any function that reads and advances those.
- V (seen live 2026-12-04, direct calls of SettlementEvent_EvaluateConditions on the game thread for location number 47, past the stock rows' 0..46): rows under that number were evaluated like a town's; an entry's first failing test skipped to the next entry, an action outside the mask skipped too, the call returned 1 with the action's bits and arguments left in the globals (opcode 31 with values 400, 5: result 0x41, dword_140D493CC = 400, 5), and 0 when no action matched the mask.

## Referenced by

- Observed behaviours: [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md)

## Notes

Fourteen opcodes (5..13, 20, 21, 23, 24, 27) only step over their words: the stock data can carry them, but they test nothing in this build.

## Open questions

? what event variable 98 counts (the old world menu prints it beside variable 97, both capped at 9999); ? what the ids v + 43007 of opcode 26 name.
