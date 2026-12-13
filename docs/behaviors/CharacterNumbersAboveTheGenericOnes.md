# CharacterNumbersAboveTheGenericOnes

- **Kind:** observed behaviour
- **Scope:** engine data (character bytes 131..255, event unit numbers)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_ResolvePreviewShape](../functions/Unit_ResolvePreviewShape.md), [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [Battle_BuildRosterTeam](../functions/Battle_BuildRosterTeam.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Above the generic markers 128..130 the stock data uses only 162..169 as character bytes, and only in the fifth entry file (keys from 512); 162 and 163 are story characters whose name rows, job names and texts are empty in this release while their code branches, job rows and command sets remain. The event scripts use 100..105, 120..139 and 240..254 as event unit numbers, a separate numbering from the character byte.

## Behavior

- M (the five stock entry files, 5,716 entries with a unit): bytes 128..130 on 972, 805 and 3,078 entries; 162 and 163 on 4 entries each, 165 on 11, 166 on 4, 167 and 169 on 3, 168 on 2; every one of 162..169 in an entry key of 512 or more (file 892); no entry uses 131..161, 164 or 170..255.
- M (stock nxd.CharaName-en and nxd.Job-en): the rows 158..170 have no name, no voice and no description; exe.job rows 160, 162 and 163 have stats and the command sets 224, 225 and 226 (the last three of the 227 stock sets), row 161 stats and no command set.
- M (the game's text, every .pzd file in English): no line names the characters 162 and 163 or the jobs 160 and 161.
- V: 162 and 163 have code of their own in the shape (163 / 164), portrait (108 / 109), face (88 / 89), state variable (1013 / 1012) and message readers, and the generic-unit shape code has cases for the jobs 160, 161 and 164 (marker + 31 / + 33).
- M (the 560 stock enhanced event scripts, the 29 instructions whose operand names a unit): the values 74..255 used are 100..105, 120..139, 240, 250, 253 and 254; they are event unit numbers (unit +401: party units are numbered from 120 by Battle_BuildRosterTeam, unnamed units down from 254), which EventRef_ResolveSlot matches first; it falls back to the character byte only for 1..73, 162 and 163.
- I: 162, 163 and the jobs 160..164 are content of an earlier edition left in the code and data with its text removed.

## Open questions

? what the entries of 165..169 are (units with a shape of their own in five story battles).
