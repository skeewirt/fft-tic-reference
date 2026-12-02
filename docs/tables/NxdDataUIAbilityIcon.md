# NxdDataUIAbilityIcon

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** NXD file
- **NXD table id:** 31
- **Rows:** 55 rows of 8 bytes
- **Keyed by:** one key: id (0..54)
- **Row layout:** [NxdDataUIAbilityIconRow](../structs/NxdDataUIAbilityIconRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Ability icon variants (55). Verdict: engine-data.

## Behavior

- V: 55 rows, one key id (0..54); measured over every row of the stock file.
- V (stock data and seen on screen 2026-12-01): the Ability table column icon picks one of the 55 pictures ui/ffto/icon/ability/texture/a_NNN_uitx; 1..20 are command pictures, 21..54 a shared set the abilities use by what they do: 32 damage (192 rows, Fire, Holy), 54 a harmful status (69: Poison, Stop), 53 a helpful status (23: Protect, Regen), 31 / 30 a stat lowered / raised (Rend Speed / Focus), 47 a reaction that strikes back (Counter, First Strike), 44 a defensive reaction (Parry), 42 support boosts, 38 / 37 Move / Jump +N. No ability has a picture of its own.
- I: the table role and the column roles are inferred from the table and column names and the measured value ranges; not traced to a reader, except where a column line says V.

## Notes

Column names are our own: a column is named only where its role was read in the code or measured over every stock row; the others are numbered by their offset. The file format is described by the NXD format records.

## Open questions

? 2 of 2 columns not decoded (see the row layout)
