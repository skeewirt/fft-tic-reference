# Job_ReadLearnedBitsForBattle

- **Address:** `0x14020D190`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Job_ReadLearnedBitsForBattle(void)`
- **Callers:** the battle ability menu builders
- **Callees:** Job_IdToIndex, Skillset_GetAbility

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies learning by being hit: sets the learned bit of every unlearned slot of the learner's current job that holds the ability that hit (3 bytes at C +162 + 3*index), then posts the learning notification.

## Behavior

- V: index from Job_IdToIndex(c +3); copies the 3 learned bytes to the stack, then for each slot tests bit (0x80 >> slot%8) of byte slot/8 and asks Skillset_GetAbility(c +18 skillset, slot).
- V: it takes no arguments: the learner is the battle record at scene object +0x148 of SceneObject_FindByUnitIndex(dword_142FCE7C8), the ability word_14186AF5C (the ability that hit; sub_14030CD08 chose both).
- V: for each of the 24 slots whose bit is clear in the stack copy and whose Skillset_GetAbility(c +18, slot) is that ability, it ORs the bit into the record (every such slot, not only the first); then it sends an AbilityLearningByBattle notification with record +444, +2 and +3.

## State touched

- Calls: [Job_IdToIndex](Job_IdToIndex.md), [Skillset_GetAbility](Skillset_GetAbility.md)

## Referenced by

- Observed behaviours: [JobArrayAccessesPutTheRecordPointerInTheIndexRegister](../behaviors/JobArrayAccessesPutTheRecordPointerInTheIndexRegister.md), [JobArraysInThePartyRecordHoldStockIndicesOnly](../behaviors/JobArraysInThePartyRecordHoldStockIndicesOnly.md), [LearnedAbilityBitFollowsTheSlot](../behaviors/LearnedAbilityBitFollowsTheSlot.md), [WhoLearnsByBeingHit](../behaviors/WhoLearnsByBeingHit.md)

## Open questions

I: name from the reads; the output list is not traced.
