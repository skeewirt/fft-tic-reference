# ReviveAndTraitorInOneHit

- **Kind:** observed behaviour
- **Scope:** battle, a result that revives a KO'd enemy and makes it a Traitor in the same hit
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md), [Battle_StatusApply](../functions/Battle_StatusApply.md), [Status_FilterPendingSets](../functions/Status_FilterPendingSets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A KO'd enemy that is revived and gets Traitor in one result gets up on the caster's side: it is listed as a guest, acts on its own, attacks its former side, and the game shows its Entice tutorial.

## Behavior

- V (live, 2026-12-20): an enemy goblin at 0 HP with KO in +0x61 and +0x1EF, hit by a result that healed 40 and removed KO while adding Undead and Traitor, read HP 40, +0x61 with only Undead (byte 0 bit 0x10) and Traitor (byte 1 bit 0x40) set, and side byte +5 = 0x40 (side bits 0: the player's side; bit 3 clear: not player-controlled).
- V (live): the next action of a player unit showed the tutorial page 'Entice and Tame' (no focus; A Done).
- V (live): the Combat Timeline marks the unit 'Guest'; at its turn it moved and struck an enemy beside it (11 damage), with no input.
- V (live): Cure on it (Undead) dealt 21 damage instead of healing.
- V (code, Battle_StatusApply): Traitor (9) and Charmed (34) take the side bits from g_BattleCasterUnit +5; Traitor also writes them into +494 and clears +5 bit 3.

## Notes

The game's own inflict records cannot both remove KO and add a status (Status_FilterPendingSets), so this was a result built with both lists.

## Open questions

? whether the unit is offered to join after the battle, as an enticed unit is (not played to the end).
