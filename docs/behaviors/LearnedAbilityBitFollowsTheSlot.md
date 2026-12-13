# LearnedAbilityBitFollowsTheSlot

- **Kind:** observed behaviour
- **Scope:** engine (learned bits)
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Job_LearnAbilityByMenu](../functions/Job_LearnAbilityByMenu.md), [Unit_IsSetAbilityLearned](../functions/Unit_IsSetAbilityLearned.md), [Job_ReadLearnedBitsForBattle](../functions/Job_ReadLearnedBitsForBattle.md), [Unit_QueueJobAbilitiesToLearn](../functions/Unit_QueueJobAbilitiesToLearn.md), [sub_14030CD08](../functions/sub_14030CD08.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md), [SaveWork_UnpackToLive_Repair](../functions/SaveWork_UnpackToLive_Repair.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit's learned state of a job is 24 bits, one per slot position of the job's skillset (3 bytes per job, bit 0x80 >> (slot % 8) of byte slot / 8); the bit belongs to the position, whatever kind of ability sits there.

## Behavior

- V (decompiled): Job_LearnAbilityByMenu finds the ability's position in the built list and sets bit 7 - (position % 8) of byte position / 8 of the job's 3-byte group (party record +123 + 3 x job index).
- V (decompiled): Unit_IsSetAbilityLearned tests the same bit for a slot number it is given (any of 0..23).
- V (decompiled): the walks over a job's slots by position stop at 24: Job_ReadLearnedBitsForBattle, Unit_QueueJobAbilitiesToLearn (two loops), sub_14030CD08, Unit_ApplySpawnRecord (two loops), SaveWork_UnpackToLive_Repair (two loops), and the ability-learning roll at 0x140271EFC.
- V (decompiled): Unit_ListLearnedSetAbilities joins the three bytes into one 24-bit mask (high byte first) and tests bit 0x800000 >> slot.
- V (arithmetic): the group of job index n starts 3 x n bytes into the array, so a 25th slot's bit would be the first bit of the next job's group.
- I: slots 22 and 23 have a learned bit and are walked by every 24-slot loop, but no stock skillset row stores them (Skillset_GetAbility answers 0 past slot 21).

## Open questions

None recorded.
