# AKnockedOutUnitBecomesACrystalAChestOrGetsUp

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BTurn_OnTurnStartStatus](../functions/BTurn_OnTurnStartStatus.md), [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [UnitWork_CopySaveFields](../functions/UnitWork_CopySaveFields.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A KO'd unit counts its countdown (+0x07) down at each of its turn starts; at the turn start after it reaches 0 an Undead unit gets up half of the time, and any other becomes a Crystal or a Chest: a Crystal 75 % of the time for the party's own units and 50 % for enemies and guests. One random dword decides both.

## Behavior

- V (code read): BTurn_OnTurnStartStatus, KO branch: countdown not 0 -> count down, the turn is not taken; at 0 an Undead unit (+0x61 bit 0x10) with bit 0 of the turn's random dword set gets up with 1 + max HP x a 15-bit random / 32768 HP; otherwise the random dword is tested against 0x10 (0x110 when +0x1EE has bit 0x08): a hit queues Crystal (+0x1BE+29 = 0x40), a miss Chest (+0x1BE+30 = 0x01).
- V (code read): UnitWork_CopySaveFields writes 11 or 8 into +0x1EE (and +0x05) of every unit built from a party save record, so bit 0x08 marks the party's own units; battle entry units take +0x1EE from their entry's side byte.
- V (seen live 2026-12-03, enemies KO'd for a test with the countdown at 1): the countdown went to 0 at each unit's next turn start and the unit turned into a Chest or a Crystal at the turn start after; an Undead one stood up with 4 HP. A KO'd unit that also had Stop gained no CT and its countdown stayed at 1.

## Open questions

? what +0x05 bit 0x04 and +0x06 bits 0x09 stand for (a KO'd unit with them skips the countdown and the roll).
