# TurnRow_SetData

- **Address:** `0x14010AAFC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TurnRow_SetData(void *main, int row, int place, int unit, int face, int palette, int hp, int max_hp, int mark, int side, int enemy_kind, int fate, int ready, int acting, const char *action, int flags)`
- **Callers:** sub_1400E5814, sub_14010BA54
- **Callees:** Str_Format

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores what one row of the turn list is to show in the battle screen's record of that row.

## Behavior

- V: a row's record is 448 bytes from main + 28432: place, +4 unit, +8 face, +12 its palette, +16 HP, +20 max HP, +24 the mark, +28 side, +32, +36, +40, +44, +48 flags, +160 the action's words (at most 259 bytes; empty = a turn).
- V: the mark keeps -1; any other value loses its top bit.
- V: nothing is drawn here: TurnRow_Refresh compares the record with the copy of what the row shows.

## State touched

- Calls: [Str_Format](Str_Format.md)

## Notes

Was sub_14010AAFC. The names of the parameters from `side` on are ours.

## Open questions

? what the values at +32 to +44 mean one by one: TurnRow_Refresh takes them for the row's look (1 to 5).
