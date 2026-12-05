# GUIFontTable_Load

- **Address:** `0x1403D9728`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char GUIFontTable_Load(_QWORD *table, __int64 unused1, __int64 unused2)`
- **Callers:** sub_1403D5934 (0x1403D5A25)
- **Callees:** sub_1403DBBBC, UITable_GetRow, UIFontSetRow_Default, sub_1403EEECC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds the in-memory UIFontSet row vector from UI table id 21: each 80-byte row starts from UIFontSetRow_Default and is then overwritten field by field from the source record.

## Behavior

- V: table[3] = table[2] (end = begin: the vector is emptied first). Vector members: begin table[2], end table[3], cap table[4] (the `a1+1` base is passed to the grow helper sub_1403EEECC).
- V: count = sub_1403DBBBC(21); for i in 0..count-1, src = UITable_GetRow(21, i); dst row is built on the stack (80 bytes) with UIFontSetRow_Default first.
- V (2026-12-03, from the disassembly 0x1403D9793..0x1403D988C): field copy, nxd record offset -> in-memory row offset: +0x04 -> +0x00 (font type for Japanese / default), +0x08 -> +0x04, +0x0C -> +0x0C, +0x10 -> +0x14, +0x14 -> +0x18, +0x18 -> +0x20, +0x1C -> +0x24, +0x20 -> +0x2C, +0x24 -> +0x30, +0x30 -> +0x3C, +0x34 -> +0x40, byte +0x38 -> +0x44 (font type for English / French / German), bytes +0x48 / +0x4C / +0x50 -> +0x48 / +0x49 / +0x4A (Simplified Chinese / Traditional Chinese / Korean), colours +0x54 -> +0x08, +0x58 -> +0x10, +0x5C -> +0x1C, +0x60 -> +0x28. The row's +0x34 / +0x38 (edge softness 0.1, five-tap switch 1.0) keep the defaults.
- V: the nxd columns +0x00, +0x28, +0x2C, +0x3C, +0x40 and +0x44 are copied nowhere and read by no other code.
- V: if end == cap it calls the grow helper sub_1403EEECC(table+1, end, &tmp); else copies five 16-byte blocks to *end and adds 80 to table[3].
- V: callers: sub_1403D5934 (0x1403D5A25) and a data ref 0x143D41560.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md), [UIFontSetRow_Default](UIFontSetRow_Default.md)
- Writes: [UIFontSetRuntimeRow](../structs/UIFontSetRuntimeRow.md)

## Referenced by

- Called by: [UiNames_InstallCoreNames](UiNames_InstallCoreNames.md)
- Observed behaviours: [SdfPaletteSlotMeaning](../behaviors/SdfPaletteSlotMeaning.md)

## Notes

Row size 80 is confirmed by both Load (add 80) and GetSetRow (/80 and *80). The UIFontSet table id is 21 (V: literal 21 in both calls).

## Open questions

? what the source row size is (largest src offset read is +0x63).
