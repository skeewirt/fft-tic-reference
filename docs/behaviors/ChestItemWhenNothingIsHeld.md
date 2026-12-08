# ChestItemWhenNothingIsHeld

- **Kind:** observed behaviour
- **Scope:** engine (the item a KO'd unit's chest holds)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_1402723EC](../functions/sub_1402723EC.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A chest holds one of the unit's seven equipment items at random; a unit with none gives a random item 240..244, re-rolled to 241..253 when the first roll lands on 245 or more.

## Behavior

- V: sub_1402723EC reads the seven item words from +26 of the unit, keeps the valid ones (Item_IsValidId) and returns one of them at random; with none it builds 240 + (13 x rand15 >> 15), and when that is 245 or more, 241 + (13 x a new rand15 >> 15). It returns 255 while the battle is being simulated.

## Open questions

? why the first roll can reach 252 but only 240..244 are kept.
