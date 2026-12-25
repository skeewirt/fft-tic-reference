# MidBattleSavePreviewsHaveNoCountCheck

- **Kind:** observed behaviour
- **Scope:** engine (battle autosave payload)
- **Area:** [Save data](../areas/save-data.md)
- **Affects:** [sub_140217EF8](../functions/sub_140217EF8.md), [SaveHeader_FillBattleFields](../functions/SaveHeader_FillBattleFields.md), [sub_1402D0080](../functions/sub_1402D0080.md), [Battle_RestoreSceneVars](../functions/Battle_RestoreSceneVars.md), [g_SaveBattleSnapshot](../globals/g_SaveBattleSnapshot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The header of a mid-battle save has room for 6 unit previews, but one is written for every unit that passes the filter. From the 7th they overwrite header fields, and from the 9th the start of the saved battle itself.

## Behavior

- V: sub_140217EF8 copies the battle image to the payload at +0x154 first (0x140217F8B) and calls SaveHeader_FillBattleFields afterwards (0x140218008).
- V: SaveHeader_FillBattleFields clears 6 preview records of 32 bytes from header +0x44, then offers records 16..20 and 0..15 to sub_1402D0080, which writes at +0x44 + 32 x count for each that passes, with no test of the count.
- V: the 7th and 8th previews (+0x104..+0x143) land on header fields written just before; the 9th (+0x144..+0x163) reaches the first 16 bytes of the battle image, the 10th bytes +0x10..+0x2F.
- V: in the battle image +0x8 and +0xC are the battle's entry key and map id (event variables 50 and 51), and +0x10 onward the month, day, weather, night flag and story event number (variables 46, 47, 35, 36, 39); Battle_RestoreSceneVars writes them all back on a resume.
- I: so a resume of a save made with 9 or more such units restores wrong battle variables. Not tried in play.

## Open questions

None recorded.
