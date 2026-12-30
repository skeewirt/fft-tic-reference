# Errands

The timed dispatch system: records, scoring, rewards, start and finish.

Functions: 42, Structures: 11, Globals: 3, Flows: 1, Observed behaviours: 6, Tables: 11.

## Functions (42)

| Name | Address | Purpose |
|---|---|---|
| [BarProfitMessage_Queue](../functions/BarProfitMessage_Queue.md) | `0x1401E3130` | Opens the line a unit speaks when an errand result (the tavern's profit result) is shown: picks one of the row's labels at random. |
| [BarTop_Setup](../functions/BarTop_Setup.md) | `0x14019F330` | Sets up the tavern's top menu (rumors, errands): the errand row is open only when situation 3220 holds. |
| [DateBits_Store9](../functions/DateBits_Store9.md) | `0x1402CD274` | Stores a date (month, day) as 9 bits at position 9 * index of a bit array: the errand finish dates and the treasure find dates. |
| [Errand_ApplyResult](../functions/Errand_ApplyResult.md) | `0x140370054` | Applies a finished errand's result to the save: event flags, gil, loot, JP and the active list. |
| [Errand_BoardInput](../functions/Errand_BoardInput.md) | `0x1402ED540` | The tavern errand board's input step: dispatch a chosen errand, collect a returned one, recall one, or leave. |
| [Errand_BuildActiveList](../functions/Errand_BuildActiveList.md) | `0x140370F38` | Fills the board list with the errands that are away (dispatched and not yet back) for the legacy list window. |
| [Errand_BuildBoard](../functions/Errand_BuildBoard.md) | `0x1402ED078` | Builds the list of errands the tavern board shows: one entry per errand record, marked as available, dispatched or returning, with the preview of the units on a dispatched errand. |
| [Errand_BuildBoardEntry](../functions/Errand_BuildBoardEntry.md) | `0x1402EE0F0` | Decides whether an errand that is not dispatched goes on the tavern board and fills its board entry. |
| [Errand_ComputeRewards](../functions/Errand_ComputeRewards.md) | `0x1402D29C0` | Computes JP and gil rewards, the grade and the bonus loot for one active errand when it ends. |
| [Errand_ConfirmDialogInput](../functions/Errand_ConfirmDialogInput.md) | `0x1402EDCC0` | Per-frame input handler of a two-choice confirmation dialog in the errand screens: moves the choice, then on confirm tests that some unit can be sent (`Errand_GetDispatchableRecord`) and that the player has enough gil. |
| [Errand_Finish](../functions/Errand_Finish.md) | `0x14036FF30` | Ends an active errand: totals the gil, queues a result entry and applies the result. |
| [Errand_GetDispatchableRecord](../functions/Errand_GetDispatchableRecord.md) | `0x1402EE37C` | Returns the save record of a unit an errand may take, or null: a live, present generic unit; story characters, the leader and the units of the 0x20 kind are refused. |
| [Errand_GetTownState](../functions/Errand_GetTownState.md) | `0x140340F84` | Tells whether a town has an errand under way or a report waiting. |
| [Errand_IsAvailable](../functions/Errand_IsAvailable.md) | `0x1402CCE20` | Decides whether an errand is offered at a town right now. |
| [Errand_IsOffered](../functions/Errand_IsOffered.md) | `0x1402EE0A4` | Whether an errand is offered at a town now: not dispatched, not completed, no delay left, and available there. |
| [Errand_LoadRecord](../functions/Errand_LoadRecord.md) | `0x1402CCDC4` | Copies one 23-byte errand (dispatch) definition out of the executable's errand data block into 23 16-bit words, resolving the two fee fields. |
| [Errand_ReactionPose](../functions/Errand_ReactionPose.md) | `0x1402D2CEC` | Chooses which reaction pose a unit shows in the errand result scene from its Brave, Faith and sex. |
| [Errand_Recall](../functions/Errand_Recall.md) | `0x1402EE1C8` | Calls off the dispatched errand selected on the board: its units come back and the errand is offered again. |
| [Errand_RollBonusLoot](../functions/Errand_RollBonusLoot.md) | `0x1402D3120` | On a successful errand (grade 0) picks a treasure or a random bonus and adds its JP and gil to the result. |
| [Errand_ScoreParty](../functions/Errand_ScoreParty.md) | `0x1402D2DB0` | Scores the 1 to 3 units sent on an errand and sets the party grade (0 best, 2 worst). |
| [Errand_SelectBoardEntry](../functions/Errand_SelectBoardEntry.md) | `0x1402ED7E0` | Opens the detail of a board errand: the tavern keeper's line, the record, and the legacy message window. |
| [Errand_Start](../functions/Errand_Start.md) | `0x14036A7D8` | Starts an errand from the prepared board selection: pays the fee, creates the active record and marks the errand started. |
| [Errand_TreasureMilestone](../functions/Errand_TreasureMilestone.md) | `0x1402D3520` | After a successful errand, reports whether the number of treasures found has reached a milestone. |
| [ErrandDays_Open](../functions/ErrandDays_Open.md) | `0x1401A2A94` | Opens the errand day picker for a board entry: copies the entry into the screen and shows its day period and the first day. |
| [ErrandDays_Set](../functions/ErrandDays_Set.md) | `0x1401A33D0` | Sets the chosen number of days, formats it into the picker's text and greys the arrow at either end of the range. |
| [ErrandDays_Step](../functions/ErrandDays_Step.md) | `0x1401A2A14` | Moves the chosen number of days by one step, clamped or wrapped between the errand's two day bounds. |
| [ErrandPicker_OnConfirm](../functions/ErrandPicker_OnConfirm.md) | `0x1401A2E90` | Turns the unit picker's button (back, pick, confirm) into the picker's result code. |
| [ErrandPicker_OnStateChange](../functions/ErrandPicker_OnStateChange.md) | `0x1401A2FC8` | The errand's unit picker page answers a new state of the tavern screen: the grid, the days, the confirm windows. |
| [ErrandPicker_SetGuide](../functions/ErrandPicker_SetGuide.md) | `0x14019E1C8` | Sets the footer of the errand's unit grid by what is picked. |
| [ErrandPicker_TogglePick](../functions/ErrandPicker_TogglePick.md) | `0x1401A2C80` | Picks or unpicks a unit on the errand's unit picker (at most 3). |
| [ErrandUnitPick_Open](../functions/ErrandUnitPick_Open.md) | `0x14036D084` | Opens the unit picker of an errand. |
| [sub_14016E60C](../functions/sub_14016E60C.md) | `0x14016E60C` | Event handler of an errand screen: on event 0x10001 shows the two treasure-progress gauges (milestone counts). |
| [sub_14016E7F4](../functions/sub_14016E7F4.md) | `0x14016E7F4` | Builds the list of the Chronicle's errand page: one 8-byte entry (errand id, sort value) for each errand completed with success, sorted by the sort value. |
| [sub_14016FFC8](../functions/sub_14016FFC8.md) | `0x14016FFC8` | Opens the errand report: resets the cursor, and shows the report window's title from the selected errand's Profit row. |
| [sub_1401A161C](../functions/sub_1401A161C.md) | `0x1401A161C` | The menu screen's decide step: it counts the entries in a list owned by the screen, reads the selected record's kind and switches the screen to the matching sub-state or help page. |
| [sub_1401A1D78](../functions/sub_1401A1D78.md) | `0x1401A1D78` | Fills the errand detail panel: the errand's title and description, and the client's name. |
| [sub_1401A4188](../functions/sub_1401A4188.md) | `0x1401A4188` | Fills the errand report window: the title line and the report text chosen by the grade of the result. |
| [sub_1402CCEE0](../functions/sub_1402CCEE0.md) | `0x1402CCEE0` | Checks the errand state on a world tick: it reads the active errand slots and their delay bytes, ages the eggs, and queues the notice of errands that are due. |
| [sub_14036A294](../functions/sub_14036A294.md) | `0x14036A294` | Errand board painter: it seeds the board object, fills the 0x5C-byte board record and lays out the title, counter and per-errand text cells. |
| [Tavern_TopInput](../functions/Tavern_TopInput.md) | `0x1402D5210` | The tavern top screen's input step: rumors, errands, or leave. |
| [TavernLevelUp_Open](../functions/TavernLevelUp_Open.md) | `0x1402D3838` | Opens the tavern's page 'Level up!' with the party's leader and a new level for the treasures or the wonders found. |
| [TownMenu_BuildItems](../functions/TownMenu_BuildItems.md) | `0x1403449B0` | Lists the town menu items of a settlement (Outfitter, Tavern, Warriors' Guild, Poachers' Den). |

## Structures (11)

| Name | Size (bytes) | Summary |
|---|---|---|
| [ErrandActiveSlot](../structs/ErrandActiveSlot.md) | 9 | One of the eight active errand slots at g_ErrandActive (9 bytes each, count g_ErrandActiveCount): a dispatch in progress or back, its errand, its days, the town it left from and up to three units. |
| [ErrandBlobHeader](../structs/ErrandBlobHeader.md) | 60 | The fifteen byte offsets at the start of the errand data block; the readers add them to the block address at run time, one per sub-table. |
| [ErrandBlobLayout](../structs/ErrandBlobLayout.md) | 2768 | Layout of the errand data block: a header of sub-table offsets followed by the errand records and the scoring and reward tables. |
| [ErrandJobFitRow](../structs/ErrandJobFitRow.md) | 22 | Job fit scores of one errand category or type row. |
| [ErrandMilestoneRow](../structs/ErrandMilestoneRow.md) | 1 | One treasure milestone. |
| [ErrandRecordRow](../structs/ErrandRecordRow.md) | 23 | One errand record in the errand data block. |
| [ErrandReportEntry](../structs/ErrandReportEntry.md) |  | The errand entry the errand report and detail windows read: three 104-byte unit blocks, then the errand id. |
| [NxdDataProfitBonusItemRow](../structs/NxdDataProfitBonusItemRow.md) | 12 | One row of the nxd.profit_bonus_item table (English text table; the other languages share the layout). |
| [NxdDataProfitClientNameRow](../structs/NxdDataProfitClientNameRow.md) | 8 | One row of the nxd.profit_client_name table (English text table; the other languages share the layout). |
| [NxdDataProfitRow](../structs/NxdDataProfitRow.md) | 40 | One row of the nxd.profit table (English text table; the other languages share the layout). |
| [NxdDataProfitTypeRow](../structs/NxdDataProfitTypeRow.md) | 20 | One row of the nxd.profit_type table (data table). |

## Globals (3)

| Name | Address | Type | Summary |
|---|---|---|---|
| [g_ErrandActive](../globals/g_ErrandActive.md) | `0x1411A71A0` | `uint8[8][9]` | The eight active errand slot records, nine bytes each: flags, errand id, town and the three dispatched unit ids. |
| [g_ErrandDelay](../globals/g_ErrandDelay.md) | `0x1411A7140` | `uint8[96]` | The per-errand delay byte, one per errand id 0..95, saved with the game. |
| [g_ErrandRow](../globals/g_ErrandRow.md) | `0x140D49430` | `uint16[23]` | The errand record the last Errand_LoadRecord call filled: the 23 record bytes widened to words, with words 8 and 10 replaced by entries of the blob's 16-bit table. |

## Flows (1)

| Name | Summary |
|---|---|
| [ErrandDayPickerFromBoardEntry](../flows/ErrandDayPickerFromBoardEntry.md) | How the chosen number of days of a dispatch is set from the board entry and confirmed. |

## Observed behaviours (6)

| Name | Scope | Summary |
|---|---|---|
| [EightErrandsAtOnce](../behaviors/EightErrandsAtOnce.md) | engine (the tavern's errand board) | The tavern refuses a new errand while eight are running. |
| [ErrandBlobReaders](../behaviors/ErrandBlobReaders.md) | engine (errand data block, 2768 bytes) | Who reads which part of the errand data block, which parts nothing reads, and the overflow reads that happen with stock data. |
| [ErrandBonusRollTableFillsTheBytesAfterTheTreasurePairs](../behaviors/ErrandBonusRollTableFillsTheBytesAfterTheTreasurePairs.md) | engine (errand data block) | The bonus roll table of the errand block has 3 tiers x 8 categories of 2 bytes (48 bytes), so the bytes 2640 to 2671 are part of it and not a gap between the tables. |
| [ErrandReportTextByGrade](../behaviors/ErrandReportTextByGrade.md) | engine (errand report) | The errand report window shows one of four Profit texts, chosen by the grade of the result and by whether a second unit was sent. |
| [ErrandStateIsSpreadOverFiveStores](../behaviors/ErrandStateIsSpreadOverFiveStores.md) | engine | An errand is an index 0..95 into five stores: its 23-byte record, a 4-bit state nibble in the event variables (864 + id), a delay byte, 9 bits of finish date and two new flags, plus the eight active slots that name... |
| [TavernErrandsOpenAtSituationCounter450](../behaviors/TavernErrandsOpenAtSituationCounter450.md) | engine | The tavern's errand row is open only when UserSituation 3220 holds: situation counter 0 (the dword at g_UserSituation +24, or +104 with the bank bit) is at least 450, which event opcode 0xE9 raises with the story. |

## Tables (11)

| Name | Storage | NXD table id | Rows | Summary |
|---|---|---|---|---|
| [ErrandActive](../tables/ErrandActive.md) | Executable memory (saved with the game) |  | 8 rows of 9 entries of 1 byte | The eight active errand slot records, nine bytes each: flags, errand id, town and the three dispatched unit ids. |
| [ErrandBlob](../tables/ErrandBlob.md) | Executable |  | 1 block of 2768 bytes | The errand data block: 96 errand records and every table the errand scoring and rewards read. |
| [ErrandDelay](../tables/ErrandDelay.md) | Executable memory (saved with the game) |  | 96 entries of 1 byte | The per-errand delay byte, one per errand id 0..95, saved with the game. |
| [ErrandJobFitCategory](../tables/ErrandJobFitCategory.md) | Executable |  | 8 rows of 22 bytes | Score a unit adds for the errand category by job column. |
| [ErrandJobFitType](../tables/ErrandJobFitType.md) | Executable |  | 3 rows of 22 bytes | Second score of a unit by errand type and job column; column 22 of the last row reads two padding bytes. |
| [ErrandTreasureMilestones](../tables/ErrandTreasureMilestones.md) | Executable |  | 8 rows of 1 byte | Treasure-count milestones of the artefact pool (rising from 1 to 31); event variables 801.. are the counters. |
| [ErrandTreasureMilestones2](../tables/ErrandTreasureMilestones2.md) | Executable |  | 8 rows of 1 byte | Treasure-count milestones of the second pool (rising from 1 to 16). |
| [NxdDataProfit](../tables/NxdDataProfit.md) | NXD file | 182 | 96 rows of 40 bytes, text in 7 languages | Errand definitions (96): title, client name link and parameters. |
| [NxdDataProfitBonusItem](../tables/NxdDataProfitBonusItem.md) | NXD file | 242 | 8 rows of 12 bytes, text in 7 languages | Errand bonus item names (8). |
| [NxdDataProfitClientName](../tables/NxdDataProfitClientName.md) | NXD file | 193 | 85 rows of 8 bytes, text in 7 languages | Errand client names (85). |
| [NxdDataProfitType](../tables/NxdDataProfitType.md) | NXD file | 243 | 8 rows of 20 bytes | Errand types (8) with three bonus item links. |
