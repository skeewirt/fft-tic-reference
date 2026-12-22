# SpriteSeq_TableForSprite

- **Address:** `0x140268EB0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `uint64_t *SpriteSeq_TableForSprite(uint16_t sprite)`
- **Callers:** sub_1401D4544, sub_14026F698 (I: the battle sprite setup)
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the sequence table a battle sprite's body plays its sequences from, by the sprite's sequence group.

## Behavior

- V: the group is byte 1 of the sprite's 4-byte attribute row (byte_140673301[4 x sprite]); groups 0..4 give g_SpriteSeqTables + 2056 x group, 5 and up g_SpriteSeqTableOther.
- V (seen live 2026-12-01, a random battle at Zeklaus Desert): seven human units' body layers held one table, two monsters another; SceneUnit_StepSequence reads the command bytes of sequence n at table[n + 1].

## Referenced by

- Called by: [SceneUnit_RunRebuild](SceneUnit_RunRebuild.md)
- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md), [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Notes

Read whole in IDA (2026-12-01); was sub_140268EB0. The body layer keeps its table at scene object +0x220 (layer state +0x28).

## Open questions

None recorded.
