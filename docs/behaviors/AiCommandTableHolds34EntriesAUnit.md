# AiCommandTableHolds34EntriesAUnit

- **Kind:** observed behaviour
- **Scope:** engine (enemy AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_140316B04](../functions/sub_140316B04.md), [Ai_ListUnitCommands](../functions/Ai_ListUnitCommands.md), [Unit_IsSetAbilityLearned](../functions/Unit_IsSetAbilityLearned.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The AI keeps one command table row of 34 four-byte entries per AI unit number: the unit's Attack, the usable actions of its primary and then its secondary command, and a closing entry; sub_140316B04 builds the row and sub_140316D24 adds one command's actions.

## Behavior

- V (decompiled): the row of a unit is g_AiCommandTable + 4 x (34 x g_AiUnitNumber[battle slot]); an entry is a word (the unit's slot << 10, plus the ability id) and the command's set byte at +2 and flags at +3.
- V (decompiled): sub_140316B04 writes the Attack entry, calls sub_140316D24 for the primary set (+0x12) and, unless the primary is a monster set (0xB0..0xDF), for the secondary (+0x13), then the closing entry (ability 367 with the bytes 0xA9 0x84) and, when fewer than 34 were written, an end byte 0xFF; it does not bound the count itself.
- V (decompiled): sub_140316D24 keeps an action when its auxiliary byte +7 has bit 7 set, its MP cost fits, the unit's state allows it, and Unit_IsSetAbilityLearned says the unit learned its slot; Throw-type, Arithmeticks and other command kinds take other paths.
- I: with the stock 16-action sets the row holds at most 1 + 16 + 16 + 1 = 34 entries, exactly its size.
- V (seen live 2026-12-03, a party unit on Auto-battle): after its AI turn its row held Attack, the four learned actions of its command and the closing entry; a call of sub_140316B04 made from outside a turn returned but left the row unchanged (a poisoned entry stayed; why was not traced).

## Open questions

None recorded.
