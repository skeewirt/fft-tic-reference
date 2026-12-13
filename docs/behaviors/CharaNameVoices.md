# CharaNameVoices

- **Kind:** observed behaviour
- **Scope:** engine (nxd.CharaName's voice link, all 1024 rows)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_GetVoicePatternId](../functions/Unit_GetVoicePatternId.md), [CharaName_GetVoicePattern](../functions/CharaName_GetVoicePattern.md), [VoicePatternSituation_Resolve](../functions/VoicePatternSituation_Resolve.md), [BattleVoice_AssignPatterns](../functions/BattleVoice_AssignPatterns.md), [UnitVoice_PlayForUnit](../functions/UnitVoice_PlayForUnit.md), [Guild_ScreenAction](../functions/Guild_ScreenAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each CharaName row names a voice in its link column: a fixed voice pattern (kind 124 and the pattern) or a VoicePatternSituation set the story picks from (Ramza, Delita, Argath, Zalbaag, Gaffgarion, Marach, Wiegraf, Meliadoul); a unit speaks with the voice of the row its name number names.

## Behavior

- M (stock nxd.CharaName-en, 1024 rows): rows 1..127 are the story characters (47 with a fixed voice, 17 with a VoicePatternSituation set, the rest with no voice, link 0:0); rows 128..255 have no name and no voice; rows 256..511 are men's names, 512..767 women's, 768..1023 monsters', all with the own-name byte set.
- M: the men's names use the fixed voices 21..35 and the women's 36..50, each voice on 14 to 20 names; the monsters' names all have voice 0 (a monster's job row gives its voice).
- M: the generic voices are the voices of named soldiers too: Lezalas 21, Fuchs 22, Diesch 23, Biggs 24, Wezlef 26, Ladd 27 (men), Lavian 36, Alicia 37 (women).
- M: the two rows of one character (a guest and a party version: Agrias 30 / 52, Mustadio 22 / 34, Rapha 25 / 41, Marach 18 / 26, Meliadoul 42 / 47, Gaffgarion 17 / 23, Wiegraf 32 / 40, Zalbaag 8 / 51) have the same voice, except Reis (15: voice 10, 72: voice 99) and Ultima (65: 74, 73: 75).
- M: named rows with no voice: Larg, Goltanna, Marcel, Simon, Delacroix, Tietra, Barrington, Valmafra, Ludovich, Ajora, Gustav, Gragoroth.
- V (seen live 2026-12-12, a battle start): BattleVoice_AssignPatterns took pattern 15 for name number 17 (Gaffgarion's set 4 at that point of the story), 3 for 30 (Agrias) and 1 for Ramza; Unit_GetVoicePatternId and CharaName_GetVoicePattern gave 15 for 17 and 21 for a man's name number 421 when called directly.

## Open questions

? which story points switch each VoicePatternSituation set (the sets' user_situation rows were not read).
