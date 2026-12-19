# WeaponFormulaByteSingleValueTests

- **Kind:** observed behaviour
- **Scope:** engine (battle formulas, AI)
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [sub_1400FA7AC](../functions/sub_1400FA7AC.md), [Reaction_PreviewOnHit](../functions/Reaction_PreviewOnHit.md), [sub_140316C90](../functions/sub_140316C90.md), [Item_GetWeaponRecord](../functions/Item_GetWeaponRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Besides the action resolver, three readers look at a weapon record's formula byte (+2), each testing single values: formula 2 keeps the weapon's inflict row as its on-hit status, formula 4 turns a reaction preview's action into ability 0's row, and the AI's weapon profile sorts formulas 6 and 7 apart from all others.

## Behavior

- V (read 2026-12-19): sub_1400FA7AC, for the two hands (index below 2): a weapon whose formula is 2 stores its inflict row index (+7) in the unit's on-hit byte (+44 + hand); any other formula goes on to the 0x80 test of that inflict row (0x1400FA864).
- V (read 2026-12-19): Reaction_PreviewOnHit: when the command kind is 8 and the weapon's formula is 4, the formula block's ability word (+8) becomes 0 and ability 0's action row is copied in (0x14030B6B6).
- V (read 2026-12-19): sub_140316C90 (the AI's weapon profile, item ids below 0x105): formula 6 gives 2, formula 7 gives 4, any other formula gives 1 (0x140316CE5); flags bit 0x10 and 0x20 of the weapon record set bits 0x80 and 0x40 of the profile byte +3.
- V: these three are the readers of +2 found among Item_GetWeaponRecord's 48 callers (a read of +2 within 40 instructions of the call); the action resolver reads its own copy of the byte.

## Notes

Found from the callers of Item_GetWeaponRecord; a reader that keeps the record pointer longer than 40 instructions would not show in that search.

## Open questions

? what the AI profile values 1, 2 and 4 mean to its planner.
