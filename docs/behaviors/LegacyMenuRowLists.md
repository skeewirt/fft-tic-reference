# LegacyMenuRowLists

- **Kind:** observed behaviour
- **Scope:** engine (classic menus)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [LegacyMenu_LoadRowList](../functions/LegacyMenu_LoadRowList.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the classic menu row lists (ui.legacy_menu_row_list_pointers) are read: signed bytes turned into row ids, counted by a separate count table.

## Behavior

- V: menu id = the signed word at +0x368 of the screen block qword_14184B230; count = tbl_LegacyMenuRowCounts[id] (0x1406804B0, signed byte, 0x1402B29F1); list = pointer[id] (the only use of the table's displacement, 0x1402B29F9).
- V: each list byte is read signed (0x1402B2A0F) and stored as the u16 row id (byte - 0x6FD5) & 0xFFFF, i.e. 0x902B + byte for 0..127 and 0x8F2B + byte for 128..255, into the live row array unk_141811320.
- V: visible rows word_1407894B0 = min(count, 7); word_1407894B2 = count - 7 when the count is 7 or more (scroll range); then BattleCommand_BuildScreen runs. There is no list terminator; the end is the count.
- M: stock counts 1..11 (menu 18 = 11). Lists of 2 or more rows sit in 0x140789458..0x140789548 (menus 0..13, 16, 18, 21, 25); one-row lists (and menu 14: two rows at 0x140782B76) point at single bytes in 0x140782A5F..0x140782B8F, each 1..7 bytes after an item other code references (0x140782A5E: SaveWork_PackFromLive / SaveWork_UnpackToLive / Battle_SnapshotLiveState; 0x140782AE1 and 0x140782AF1: sub_14021C620; 0x140782AE4: sub_1402383C8; 0x140782B2C: BattleMenu_RunStep; 0x140782B74: BattleMenu_ConfirmListEntry; 0x140782B8C: sub_140237A84).
- V: menu 14 = {48, 91} at 0x140782B76 overlaps menu 17 = {91} at 0x140782B77; menus 19 and 20 are both {63}; 42 and 43 both {90} at different bytes.
- V: slots 48 and 49 are past the count table (its bytes 48.. are 0, 0, 122, 0: the next object) and no reader indexes them.
- ?: whether those other readers' extents cover the list bytes (the bytes may be fields of those objects) was not proven.

## Open questions

? whether the single-byte lists overlap fields of the objects before them.
