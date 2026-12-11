# BattleInput_Ctor

- **Address:** `0x1401F6C6C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleInput_Ctor(BattleInput *input)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Initialises the battle input object and builds its list of mouse-collision widgets from the UIMouseCollision table.

## Behavior

- V: sets the vtable to the battle input's and clears its fields (including the large block at +688264..+689020).
- I: walks UIMouseCollision (329) rows and resolves each row's UIAddon to a widget like UIMouseCollision_FindWidget (the loop starts with a fetch of table 329).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md)

## Notes

Name is ours. Only the start of the function and the table fetch were read for this record.

## Open questions

? the rest of the body.
