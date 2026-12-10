# CommandCard_Fill

- **Address:** `0x140335140`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *CommandCard_Fill(void *card, int set, uint8_t card_kind, void *unit)`
- **Callers:** sub_14022CBE4, EventMenu_NodeListTask
- **Callees:** AbilityRow_FillFromKey, UnitWork_FindJobBySkillset, JobRecord_FromJobId

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the help card of a battle command: its name and description from the command's row, and the job record of the job that holds it.

## Behavior

- V: the name part (card + 1408) is AbilityRow_FillFromKey with the key {set, 1}: the command's JobCommand row (its name and description).
- V: set 1 (Attack): the job part (card + 1488) is JobRecord_FromJobId with the unit's job byte (+3).
- V: card kind 5 or 6: the job is UnitWork_FindJobBySkillset(unit, set), the first job of the unit's list that holds the set, else the unit's own job; then JobRecord_FromJobId with it, the unit's byte +6 and its job byte +3.
- V: any other card kind: only the name part is filled.

## State touched

- Calls: [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md), [UnitWork_FindJobBySkillset](UnitWork_FindJobBySkillset.md), [JobRecord_FromJobId](JobRecord_FromJobId.md)

## Notes

Name is ours (was sub_140335140). The card is 1584 bytes (CommandCard_Init); the callers keep it in 1600.

## Open questions

None recorded.
