# JobPage_ListInput

- **Address:** `0x1401312C8`
- **Area:** [Job tree](../areas/job-tree.md)
- **Prototype:** `unsigned __int64 JobPage_ListInput(void *page, DWORD *event, unsigned a3, unsigned a4)`
- **Callers:** sub_14012E82C
- **Callees:** Input_TestAction, JobChangeAddon_SetState, Announce_RaiseWithBattleArgs, sub_1400F4BCC, sub_1400FCE48, sub_140131688, sub_140131734, sub_140132B34, sub_1402A291C, sub_1402A2964, sub_1402A34C4, sub_1402A7D9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the pad while the Learn Abilities list has the focus: scrolling, tabs, and confirm on a row.

## Behavior

- V: runs in the page's state 9 (dword page +19008), called by sub_14012E82C.
- V: the row under the hand is dword page +3672; the rows are a vector at page +11656, 180 bytes each: +64 the ability, +156 its JP cost, +160 the unit's JP or -1 when it is learned, +177 innate, +178 not learnable (written by EquipAbilityList_FillEntry).
- V: confirm (action 0x1A, or the mouse byte +19035): a row with +178 set gives announcement 26; a row whose cost is covered opens the question (JobChangeAddon_SetState 10); too little JP gives 24; a learned row (+160 below 0) gives 25 and nothing else (0x1401314C8).
- V: other refusals before the row is looked at: page +19020 of 2 or 3 gives 205, page +19012 of 1 to 3 gives 25.
- V: a yes to the question sets the row's +160 to -1 and hands event 1407 to JobScreen_UpdateState, which spends the JP; the rows are not built again.

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [JobChangeAddon_SetState](JobChangeAddon_SetState.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [sub_1400F4BCC](sub_1400F4BCC.md), [sub_1400FCE48](sub_1400FCE48.md), [sub_140131688](sub_140131688.md), [sub_140131734](sub_140131734.md), [sub_140132B34](sub_140132B34.md), [sub_1402A291C](sub_1402A291C.md)

## Notes

Was sub_1401312C8.

## Open questions

? the words of announcements 24, 25, 26, 201 and 205.
