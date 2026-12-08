# ChickenBelowBraveTen

- **Kind:** observed behaviour
- **Scope:** engine (status 21, Chicken)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md), [BTurn_OnTurnStartStatus](../functions/BTurn_OnTurnStartStatus.md), [Unit_ChangeBattleStat](../functions/Unit_ChangeBattleStat.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brave below 10 makes a unit a Chicken; Brave 10 or more takes it away. A Chicken is played by the AI and is drawn as a chicken.

## Behavior

- V: Battle_ApplyActionResult (cmp byte ptr [rdi+2Bh], 0Ah at 0x14030A929) puts Chicken in the result's add list (+0x1F) below 10 and in its remove list (+0x24) at 10 or more.
- V: BTurn_OnTurnStartStatus (the same compare at 0x14030FB78) only adds it: below 10 it sets bit 0 of the turn result's +0x27 and +0x18 = 0x81.
- V (tested live 2026-12-07, both limits raised to 101 in memory): every unit became a Chicken at its turn start, drawn as a chicken with the status icon; Ramza as a Chicken got no command menu (the AI moved him away from the enemies), and the enemies only ran.
- V (seen in that test): a Chicken's current Brave (+0x2B) rose to 100 over its turns while its base Brave (+0x2A) stayed. A write watch on Ramza's +0x2B saw Unit_ChangeBattleStat (0x14030C0E0) raise it by 1 and sub_14038B104 put it back, over and over (I: the AI simulating an action). I: a Chicken gains Brave at each of its turns.

## Open questions

? where the per-turn Brave gain of a Chicken is decided.
