# PoachersDen_RouteInput

- **Address:** `0x1401AF7CC`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `unsigned __int64 PoachersDen_RouteInput(void *den, __int64 state, DWORD *event)`
- **Callers:** PoachersDen_OnCommand
- **Callees:** PoachersDen_TopMenuStep, PoachList_ApplySort, PoachSell_FillRow, SceneVar_Read, Announce_RaiseWithBattleArgs, sub_1401B1944, sub_1401B1998, sub_1401B222C, sub_1401B28D8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hands the input of the Poachers' Den screen to the part that is up, by the state number in g_SceneIdWord.

## Behavior

- V: states 14 (top) and 42 (first visit) go to PoachersDen_TopMenuStep; 15 the carcass list, 16 its amount, 18 the sale list, 19 its amount; 38 and 39 the two sort popups; 40 and 41 the two confirm windows.
- V: state 15, a confirm on a row (48-byte entries at den +144..+152): refused with announcement 561 when the count held (+16) is 99 or more, with 562 when gil (scene variable 44) is below the fee (+32), and silently when the stock (+28) is 0 or less; else state 16.
- V: state 18: a confirm on a valid row gives state 19.
- V: state 38, command 71: PoachList_ApplySort(den, 1), redraw, state 15; state 39, command 73: PoachList_ApplySort(den, 0), state 18.

## State touched

- Calls: [PoachersDen_TopMenuStep](PoachersDen_TopMenuStep.md), [PoachList_ApplySort](PoachList_ApplySort.md), [PoachSell_FillRow](PoachSell_FillRow.md), [SceneVar_Read](SceneVar_Read.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md)

## Notes

Was sub_1401AF7CC.

## Open questions

None recorded.
