# TurnList_Build

- **Address:** `0x14030FFC4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int __fastcall TurnList_Build(uint8_t *list, int mode, int fillCurrent)`
- **Callers:** `Battle_TimelineBuildList` (`0x1402333E8`), `Unit_ListUsableAbilities`, `Unit_ListLearnedSetAbilities`, `BTurn_ForecastIndex`, `BTurn_ForecastUnitAt`, `BTurn_PreviewAction` (six direct calls)
- **Callees:** `TurnList_InsertEntry` (`0x140310490`), `sub_14030FE18`, `AbilityAction_GetRecord`, `sub_1402607C0`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the 40-entry turn-order forecast: simulates each unit's CT until it reaches 100, inserts entries sorted by
time, and adds the entries of pending (charging) actions.

## Behavior

- V: clears 40 entries to `0xFFFFFFFF`.
- V: unless `mode == 2` or `fillCurrent == 1`, inserts the unit currently marked active (`+0x1B8 != 0`) at time 0.
- V: for each of the 21 records (`g_BattleUnitTable`, stride 512): skips units for which `sub_14030FE18` returns
  true (dead/removed/statuses); reads the Stop bit (`+0x64 & 0x02`) with the
  ticks of Stop left (byte `+0x6C`) and the Sleep bit (`+0x65 & 0x10`) with the ticks of Sleep left (`+0x71`).
- V: the time simulation: `ct = unit[0x41]`, `speed = max(unit[0x40], 1)`; while `ct < 100` add speed (halved by
  Slow via `+0x64 & 4`, x1.5 by Haste via `+0x64 & 8`), incrementing a tick counter; after the tick, `ct %= 100`
  and the entry time is `(tick << 8) - ct + 100`. Up to 40 entries and 255 ticks per unit.
- V (2026-12-27): a pending action (counter `+0x18D` not `0xFF`) adds an entry with `0x40` and its ability (bit 8 in
  flag `0x80`) at time `(T + counter + 1) x 256`, T being the larger of the Stop and Sleep ticks left. The added tick is
  there when `g_BattleTurnPhasePrev` is 9 (`0x14030FFF6`) and is left out only for a counter of 0 on the unit with the
  turn in mode 3.
- V (2026-12-27): a performing unit (`+0x61 & 0x01`) has its entry repeated every charge time of the ability
  (`AbilityAction_GetRecord(ability)[12] & 0x7F`, also stored at `+0x1BD`) until the tick passes 255 or 39 repeats.
- V: the second argument is the mode: 1 lists CT turns only (no pending actions), 2 pending actions only; 3 is passed by
  `BTurn_PreviewAction` (`0x14030FF16`). No AI function calls this routine; an earlier reading that mode 3 is the AI
  prediction was wrong.
- V: the third argument set to 1 leaves out the acting unit's time-0 entry at the start and puts it at the front of the
  list at the end.
- V: when fewer than 40 entries were inserted, the rest repeat the slots of the earlier entries in order, with no
  flags, byte 1 = 0 and the time of the last inserted entry (not copies of the last entry).
- V: entry byte 0 is the slot in bits 0..4 plus flags and a slot of 31 ends the list, so slots 0..30 can be listed
  (record TurnListEntry).
- V: returns `-1` when nothing was inserted, else 0.
- V (2026-12-26): the acting unit's first entry (time 0) is not counted: when the rest of the list is filled with repeats, the last built entry is written over.
- V (2026-12-26): byte 1 of an entry is written only for a pending action other than a jump; the entry of a turn keeps what lay there.

## State touched

- Calls: [TurnList_InsertEntry](TurnList_InsertEntry.md), [sub_14030FE18](sub_14030FE18.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)

## Referenced by

- Called by: [BTurn_PreviewAction](BTurn_PreviewAction.md), [Battle_TimelineBuildList](Battle_TimelineBuildList.md)
- Observed behaviours: [SlotIndexCarriersAreBytesAndFiveBits](../behaviors/SlotIndexCarriersAreBytesAndFiveBits.md), [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

The IDB/exported name is `TurnList_Build` (kept: `symbols/functions.json` and the `TurnList_InsertEntry` sheet already
use it; renaming to a `BTurn_*` name would break those references). The low 5 bits of entry byte 0 are the unit slot; 31 (0x1F) ends the list.

## Open questions

The exact tie-break of equal times (the insertion is a stable "first time above" shift, so equal times append after).
