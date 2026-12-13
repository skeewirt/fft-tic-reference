# BattleAbilityListsReadOnlySlots0To15

- **Kind:** observed behaviour
- **Scope:** engine (battle ability list, enemy AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Unit_ListUsableAbilities](../functions/Unit_ListUsableAbilities.md), [Ai_ListUnitCommands](../functions/Ai_ListUnitCommands.md), [sub_140388EB4](../functions/sub_140388EB4.md), [sub_14038BF34](../functions/sub_14038BF34.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle's list of a command's usable abilities, its twin, and the enemy AI's action choice read only slots 0..15 of a skillset; the battle list also appends any id it does not treat as an action, so a passive id in slots 0..15 would be offered as an entry.

## Behavior

- V (decompiled): Unit_ListLearnedSetAbilities and Unit_ListUsableAbilities loop slot 0..15 (the exit test is slot + 1 >= 16); slots 16..23 are never read there.
- V (decompiled): in Unit_ListLearnedSetAbilities an id of 1..367 is checked against its action record, 406..413 is mapped through the charge table, and every other non-zero id is appended to the output list as it is.
- V (decompiled): sub_140316D24 (the AI's command table) walks positions 0..15 of the built list and skips an id whose ability auxiliary byte +7 has bit 7 clear; sub_140388EB4 walks positions 0..15; sub_14038BF34 picks a position with a random number masked to 4 bits (0..15).
- V (seen live 2026-12-03, same set, a random battle): with Salve's learned bit (slot 16) set, the battle Fundaments list showed Throw Stone and Counter Tackle and no Salve; A on Counter Tackle opened nothing and the unit stayed not acted.
- I: so the enemy AI would not choose an action stored in slots 16..21 either (its walks are bounded the same way; not seen live).

## Open questions

None recorded.
