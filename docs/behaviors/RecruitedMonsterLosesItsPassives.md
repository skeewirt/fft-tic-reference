# RecruitedMonsterLosesItsPassives

- **Kind:** observed behaviour
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md), [PartyUnit_WriteBackToSave](../functions/PartyUnit_WriteBackToSave.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A monster joins with the reaction, support and movement ability it fought with, and the menus drop them.

## Behavior

- V: UnitWork_StoreToSaveSlot writes battle record +0x14..+0x19 to save record +8..+0x0D for a monster too.
- V: PartyUnit_FillFromWork fills the party record's ability words only for a human (party +0x3E 0).
- V: PartyUnit_WriteBackToSave writes the party record's five ability words back before it looks at that flag, so a monster's become 0.

## Open questions

None recorded.
