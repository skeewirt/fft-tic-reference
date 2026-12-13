# ClassicTextList

- **Kind:** file format
- **Extension:** `.mes`
- **Area:** [Data access](../areas/data.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

`fftpack/text_sys/9999_sys_*.<lang>.mes` (English in pack `0002.en.pac`): the Classic mode's name lists, one entry per id, each entry ended by the byte 0xFE, in the Classic character code (not UTF-8). `9999_sys_jobn` = job names (170 entries, by job id), `9999_sys_commandn` = command set names (228, by skillset id), `9999_sys_abilityn` = ability names (513, by ability id), `9999_sys_map_symb` = the 43 world map locations. The item names are a list inside `0039_event_world.en.lzw` (item id n = entry 175 + n there).

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="entries"></a>0 | entries | `byte[]` | V | Entry n runs from the end of entry n-1 to the next 0xFE that is not the second byte of a two-byte code; an empty entry is a lone 0xFE. |
| <a id="character_code"></a>0 | character_code | `byte` | V | 0x00..0x09 = '0'..'9', 0x0A..0x23 = 'A'..'Z', 0x24..0x3D = 'a'..'z', 0x76 '+', 0x77 '-', 0x78 '.', 0x7A ':', 0x7D apostrophe, 0x88 and 0xFA a space; 0xD0..0xF9 lead a two-byte code (not decoded). Matched by decoding the four lists and comparing with the Enhanced English tables: 237 of 253 item names, 452 of 512 ability names and 217 of 227 command names came out identical, the rest differ by wording (below). |

## Behavior

- V: the lists are in the same English script as the Enhanced tables (Netherseer, Fell Knight, Arithmeticks), with older wording in places: Hi-Potion / High Potion, Vampire / Blood Drain, Climhazzard / Ascension, Brave Slash / Braver, Martial Arts / Pugilism, Magicks / Magick Arts, Defend / Evasive Stance, Move +1 / Movement +1, Cachusha / Hairband, Serpentarius / Keeper of Darkness (job 151), Squire / Gallant Knight (job 3, Ramza's last job row).
- V: the job list names the story jobs whose Enhanced English name is empty: 6 Ark Knight, 10 and 11 Duke, 14 High Confessor, 19 Elder, 24 Cardinal, 28 Commoner, 29 Grand Duke, 33 Witch of the Coven, 35 Viscount, 49 False Saint, 53..56 Chemist, White Mage, Black Mage, Mystic, 152 Holy Dragon; 0 and 57..59 are empty here too, 142..149 hold a two-byte code pair. The command list names 24 empty Enhanced sets (30 Unyielding Blade, 73 Esper, 104 Summon Gigas, 126 Divine Providence, 173 The Dark, 188 All Skills and others).
- V: two Enhanced placeholders are named here: ability 483 'A483' = 'CT 0', 508 'A508' = 'Stealth'.
- I: the Enhanced game does not read these copies (see PanzerTextFile); the Classic mode's job names come from its own text block (the classic title reads job names entry by entry from it).

## Referenced by

- Observed behaviours: [StoryJobNamesByLanguage](../behaviors/StoryJobNamesByLanguage.md)

## Open questions

? the two-byte codes (0xD0..0xF9 + a byte): which glyphs they draw.
