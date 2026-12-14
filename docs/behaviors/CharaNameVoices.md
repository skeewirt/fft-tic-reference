# CharaNameVoices

- **Kind:** observed behaviour
- **Scope:** engine (nxd.CharaName's voice link, all 1024 rows)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_GetVoicePatternId](../functions/Unit_GetVoicePatternId.md), [CharaName_GetVoicePattern](../functions/CharaName_GetVoicePattern.md), [VoicePatternSituation_Resolve](../functions/VoicePatternSituation_Resolve.md), [BattleVoice_AssignPatterns](../functions/BattleVoice_AssignPatterns.md), [UnitVoice_PlayForUnit](../functions/UnitVoice_PlayForUnit.md), [Guild_ScreenAction](../functions/Guild_ScreenAction.md), [AfterBattle_ShowBraveFaithWarnings](../functions/AfterBattle_ShowBraveFaithWarnings.md), [AfterBattle_ShowLeavingUnits](../functions/AfterBattle_ShowLeavingUnits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each CharaName row names a voice in its link column: a fixed voice pattern (kind 124 and the pattern) or a VoicePatternSituation set the story picks from (Ramza, Delita, Argath, Zalbaag, Gaffgarion, Marach, Wiegraf, Meliadoul); a unit speaks with the voice of the row its name number names.

## Behavior

- M (stock nxd.CharaName-en, 1024 rows): rows 1..127 are the story characters (47 with a fixed voice, 17 with a VoicePatternSituation set, the rest with no voice, link 0:0); rows 128..255 have no name and no voice; rows 256..511 are men's names, 512..767 women's, 768..1023 monsters', all with the own-name byte set.
- M: the men's names use the fixed voices 21..35 and the women's 36..50, each voice on 14 to 20 names; the monsters' names all have voice 0 (a monster's job row gives its voice).
- M: the generic voices are the voices of named soldiers too: Lezalas 21, Fuchs 22, Diesch 23, Biggs 24, Wezlef 26, Ladd 27 (men), Lavian 36, Alicia 37 (women).
- M: rows with the same name have the same voice (Ramza 1..3, Delita 4..6, Alma 20 / 44 / 48, Agrias 30 / 52, Mustadio 22 / 34, Rapha 25 / 41, Marach 18 / 26, Meliadoul 42 / 47, Gaffgarion 17 / 23, Wiegraf 32 / 40, Zalbaag 8 / 51), except Reis (15: voice 10, 72: voice 99) and Ultima (65: 74, 73: 75).
- M (stock nxd.VoicePatternSituation, 18 rows): the story sets give these patterns, first row first: 1 Ramza 1, 2, 2; 2 Argath 14, 52; 3 Wiegraf 65, 66; 4 Gaffgarion 15, 53; 5 Zalbaag 20, 63; 6 Marach 56, 6; 7 Meliadoul 59, 8; 8 Delita 13, 18 (Unit_GetVoicePatternId walks a set from its last row).
- M: the lines spoken in a voice are rows keyed by its pattern: UnitHelpMessage (572 rows) and UnitCommunMessage (72) have patterns 1..17, 21..50, 78..94, 98 and 99; UnitBarProfitResultMessage (240, the errand report) has 21..50 only, 8 rows each.
- V: a pattern with no row speaks no line: UnitHelpMessage_PickLine and UnitMessage_Queue return without queuing when the finder gives no row, BarProfitMessage_Queue when the (pattern, key) row is missing; Errand_ShowResultUnit clears its text buffer and the voice record before asking, so the report then has no quote.
- V (seen live 2026-12-12): opening a unit's Status plays a line through UnitVoice_PlayForUnit; opening the dismissal prompt (pad BACK held on Status) queues a UnitCommunMessage line through UnitMessage_Queue (kind 2), shown above the prompt.
- V: the after-battle lines are rows of the unit's pattern too: AfterBattle_ShowBraveFaithWarnings reads table 190 (nxd.UnitWarnMessage) and AfterBattle_ShowLeavingUnits table 191 (nxd.UnitPartMessage), column +4 for Brave, +8 for Faith; the message numbers the after-battle lists keep (the classic ones) are not what these screens show.
- V (seen live 2026-12-13, tested limit): the line tables are read by any pattern number: rows keyed 1000 in UnitWarnMessage, UnitPartMessage and UnitCommunMessage were shown when the pattern given was 1000; their columns name label rows (nxd.ScionLabels: a line id and the ScionFiles row of its file), and a line written into nxd/text/unitlines/unitlinespt001.pzd under id 400000 with such a row (ScionFiles row 2058) was shown in the balloon.
- M: named rows with no voice: Larg, Goltanna, Marcel, Simon, Delacroix, Tietra, Barrington, Valmafra, Ludovich, Ajora, Gustav, Gragoroth.
- V (seen live 2026-12-12, a battle start): BattleVoice_AssignPatterns took pattern 15 for name number 17 (Gaffgarion's set 4 at that point of the story), 3 for 30 (Agrias) and 1 for Ramza; Unit_GetVoicePatternId and CharaName_GetVoicePattern gave 15 for 17 and 21 for a man's name number 421 when called directly.

## Open questions

? which story points switch each VoicePatternSituation set (the sets' user_situation rows were not read).
