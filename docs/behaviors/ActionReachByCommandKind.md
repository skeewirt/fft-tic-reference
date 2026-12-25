# ActionReachByCommandKind

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md), [sub_14027F974](../functions/sub_14027F974.md), [sub_14027F270](../functions/sub_14027F270.md), [BattleRange_MarkWeaponReach](../functions/BattleRange_MarkWeaponReach.md), [AbilityActionRecords](../tables/AbilityActionRecords.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which tiles an action may be aimed at. `BattleRange_MarkRing` is the one builder: the target prompt, the check of the confirmed tile, reactions, the Mime's copy and the enemy AI all call it. The command's kind decides how the reach is made.

## Behavior

- V: plain, monster, terrain and Iaido commands: the ability's action record: +0 the range (255 the whole map), +2 the height in map steps when +3 has 0x08, +3 bit 0x10 straight lines, 0x01 without the user's own tile, 0x20 the weapon's reach.
- V: Attack and Aim: the weapon in the right hand, else the left, else bare hands.
- V: Items: a radius of 1, or 4 with the Throw Items passive or for a Mime; Throw: the user's Move, without its own tile. Neither looks at heights.
- V: the request's word +8 holds the item of an Items, Throw or Iaido action. A consumable's ability number is its item number + 128; a throw's is the one of 382..393 whose item type is the item's; an Iaido's is the item number + 38.
- V: a request whose record has range 0 and +3 bit 0x02 without 0x20 is aimed at the user itself (answer 2); no tile marked is answer 3.

## Open questions

None recorded.
