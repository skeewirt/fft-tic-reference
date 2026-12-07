# AbilityLearnedByBeingHit

- **Kind:** observed behaviour
- **Scope:** engine (ability aux flags3 bit 0x20)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_14030CD08](../functions/sub_14030CD08.md), [Ability_GetAuxRecord](../functions/Ability_GetAuxRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An ability whose AbilityAux flags3 has bit 0x20 can be learned by a unit it hits, when the unit's job skillset lists it.

## Behavior

- V: after an action whose ability has the bit, sub_14030CD08 names the first unit (other than the user) that was hit, has no status of group 4, whose job's skillset lists the ability and who has not learned it, with chance AbilityAux +2 percent per candidate slot.
- V: flags3 bit 0x80 is the opposite switch for JP learning: the ability is left out of the Learn list (JobAbilityList_Build) and a learned one gets token flag 0x6000 instead of 0x4000.
- V (seen live 2026-12-06, Enhanced, Ultima at learn percent 100 cast by an ally): the learner is asked first. A window 'That ability can be learned! Acquire Ultima?' with Yes / No (the glove on Yes) opens when the action resolves, during whichever unit's turn it is; Yes shows 'Ultima learned!' with Close, and the ability is listed in the learner's command at once. The first time it happened a tutorial page 'Abilities Learned in Battle' (A Done) came before the window.
- V (seen live): of the units the area hit, a unit that had already learned the ability was not asked.

## Open questions

? what No does (not tried); ? the order of the windows when several units can learn from one action.
