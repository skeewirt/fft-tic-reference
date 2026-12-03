# SkillsetAbilityKindComesFromTheIdNotTheSlot

- **Kind:** observed behaviour
- **Scope:** engine (skillset readers)
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Skillset_BuildAbilityList](../functions/Skillset_BuildAbilityList.md), [Skillset_BuildTabAbilityList](../functions/Skillset_BuildTabAbilityList.md), [JobAbilityList_Build](../functions/JobAbilityList_Build.md), [sub_14028A474](../functions/sub_14028A474.md), [sub_140392620](../functions/sub_140392620.md), [Party_CountMasteredJobs](../functions/Party_CountMasteredJobs.md), [Unit_BuildJobUnlockMask](../functions/Unit_BuildJobUnlockMask.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Outside battle the game sorts a skillset's abilities into action, reaction, support and movement by the ability id, not by the slot that holds it: the 16 / 6 split of a 22-slot set is a convention of the data, and the job screens, the learn lists and the passive pickers would list an ability under its own kind from any slot.

## Behavior

- V (decompiled): Skillset_BuildAbilityList fills 24 entries from slots 0..23 and keeps or clears each one by the id's class (below 0x1A6, 0x1A6..0x1C5, 0x1C6..0x1E6, above) against the caller's class mask; the slot number plays no part.
- V (decompiled): JobAbilityList_Build, Skillset_BuildTabAbilityList and sub_140392620 walk all 24 entries and keep an entry by the tab's id window (1..421, 422..453, 454..485, 486..509); sub_14028A474 walks the 24 entries of the list it is given.
- V (decompiled): Party_CountMasteredJobs and Unit_BuildJobUnlockMask build with class mask 15 (every kind) and walk 24 entries.
- V (seen live 2026-12-03, the Squire's set with Counter Tackle, id 436, in slot 3 and Salve, id 149, in slot 16): the Learn Abilities page listed Salve under Action Abilities (last, after Throw Stone) and Counter Tackle under Reaction Abilities; learning Counter Tackle there spent its 180 JP and set bit 0x10 of the job's first learned byte (slot 3); the Status Reaction picker then offered it and equipped it (battle record +0x14 = 436).

## Notes

The positional readers are in BattleAbilityListsReadOnlySlots0To15 and GeneratedUnitPassivesReadOnlySlots16To21.

## Open questions

None recorded.
