# g_ReactionGateTable

- **Kind:** global
- **Address:** `0x14067F730`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `uint8[32]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the game carries out each reaction, one byte per reaction id 422..453: what kind of result it has, whom it lands on, whether it is only shown, whether it sets off an action.

## Behavior

- V: sub_1403095E4 indexes it by id - 422. The values are 6 for the ids 422..433, then 42, 41, 41, 41, 6, 6, 45, 41, 41, 6, 14, 16, 14, 16, 16, 16, 16, 16, 16, 25 for 434..453; the low two bits are 1 for the ids 435, 436, 437, 440, 441, 442 and 453.
- V: the byte for id 443 is 6 (the same as the self-targeting reactions 422..433).
- V (2026-12-28): the low two bits: 1 = no result of its own (sub_1403095E4 answers 0 at once and the action built for the reaction resolves as any other).
- V (2026-12-28): bit 0x04 = it lands on the reacting unit itself, bit 0x08 = the ordinary target list of its action is built (sub_140281A64, 0x140281AB4).
- V (2026-12-28): bits 0x10 and 0x20: BattleAction_ReleaseCharged (0x140282F7A) starts no reaction ability of its own for an id that has either. 0x20 stands on the ids that set off another action (434 to 437, 440 to 442), 0x10 on those that are only shown or counted elsewhere (445, 447 to 453).
- V (seen live 2026-12-28): Earplugs (448, value 16) shows its name and does nothing; with 6 in its place the reaction is carried out like the self-targeting ones.

## Referenced by

- Described by tables: [ReactionGates](../tables/ReactionGates.md)
- Observed behaviours: [AfterDamageReactionChain](../behaviors/AfterDamageReactionChain.md)
- Read by: [sub_1403095E4](../functions/sub_1403095E4.md)

## Notes

The table is 32 bytes (the next data starts at 0x14067F750).

## Open questions

None recorded.
