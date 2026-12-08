# PanzerTextFile

- **Kind:** file format
- **Extension:** `.pzd`
- **Area:** [Data access](../areas/data.md)
- **Read by:** [PanzerText_Open](../functions/PanzerText_Open.md), [PanzerLabel_Open](../functions/PanzerLabel_Open.md), [PanzerText_PlayLineVoice](../functions/PanzerText_PlayLineVoice.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

`nxd/text/<group>/<name>.<lang>.pzd` (packs `0004.<lang>.pac`; groups scenario, battlelines, battlevoice, unitlines, unitvoice, facilitylines, facilityvoice, movie): the Enhanced game's spoken and story lines, one file per scene or speaker group and language. A serialized record list: a header, the line entries, a type table, a string pool and a footer.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>0 | magic | `char[4]` | V | `PZDF`. |
| <a id="version"></a>4 | version | `uint32` | V | 2 in every file; the text resource refuses another version. |
| <a id="entries_offset"></a>32 | entries_offset | `uint32` | V | Where the entry table starts: 0x30 in every file (bytes 8..31 and 40..47 are 0). |
| <a id="entry_count"></a>36 | entry_count | `uint32` | V | The number of lines. |
| <a id="entries"></a>48 | entries | `Entry[entry_count]` | V | 0x20 bytes each: +0 u32 line id; +4 u32 the text (offset from the entry's start); +8 u32 union type and +0xC u32 row: the speaker (type 24 = a row of nxd.Speaker); +0x10 u64 the voice clip path (offset from the entry, 0 = none; `sound/voice/.../*.sab`); +0x18 u64 a third string (empty in every English file). |
| <a id="type_table"></a>0 | type_table | `TypeTable` | V | After the entries: u32 0x20 (where its rows start, from itself), u32 the row count, 24 bytes of 0, then per type u32 the name's offset (from its row) and u32 the type's size (one row, `Speaker`, 4). |
| <a id="strings"></a>0 | strings | `char[]` | V | UTF-8 with a 0 end, each distinct string kept once, in the order line text, voice, third string, entry by entry, then the type names; 0 bytes to a multiple of 4. The text carries the game's tags (`<center>`, `<scale=1.4>`) and line breaks. |
| <a id="footer"></a>0 | footer | `Footer` | V | `BVLD`, u32 1, i32 the type table's offset counted from `BVLD`, u32 0. |

## Behavior

- V: line ids are unique over all 631 English files (300000 .. 357594): a line is named by its id alone.
- V: a file's entries are not in id order (scenario0040 lists 302173 before 300047).
- V: an event's file is its ScenarioId row -> nxd.ScionFiles (table 169, the path) -> PanzerText_Open; battle and unit lines go through nxd.ScionLabels (table 170: a label key -> the ScionFiles row and the line id) -> PanzerLabel_Open; the line shown is the entry whose id matches.
- V (seen live 2026-12-07): with facilitylinesfa001.en.pzd rebuilt with three greetings changed, Dorter's Outfitter greeted with a changed line (351450): the merchant's file is read when the shop opens.
- V: the named classic text copies in the packs (fftpack/text, fftpack/text_sys: 1,830 .mes / .lzw files) match no file of the fftpack the Enhanced game reads by number (system/ffto/fftpack.en.bin through GameData_ReadSectors) by size and CRC. I: the Enhanced game does not read them.

## Open questions

? what the third string is for (empty in every English file).
