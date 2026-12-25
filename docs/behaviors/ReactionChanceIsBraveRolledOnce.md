# ReactionChanceIsBraveRolledOnce

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Rng_Percent](../functions/Rng_Percent.md), [Formula_42_Speechcraft](../functions/Formula_42_Speechcraft.md), [Formula_99_SpeedTimesWeaponPower](../functions/Formula_99_SpeedTimesWeaponPower.md), [Reaction_RollOnHpDamage](../functions/Reaction_RollOnHpDamage.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every reaction the game rolls for goes through Rng_Percent(range, Brave), which answers 0 when the reaction comes. Four reactions that make an attack miss also show 100 less Brave as the attack's hit figure.

## Behavior

- V: the twelve calls (address after the call: reaction): 0x140282D39 First Strike 453; 0x14030B104 Shirahadori 451; 0x14030B17A Archer's Bane 452; 0x14030831C Earplugs 448; 0x1403093DC Sticky Fingers 450; 0x14030BCD5 the reaction 445; 0x14030BD5D 444; 0x14030BD99 446; 0x14030BDF7, 0x14030BE4D, 0x14030BEA3 and 0x14030BEE3 the reactions whose id is the argument of their routine (on an effect value, on HP damage, at Critical, on MP cost).
- V: the figure for 451, 452, 448 and 450 is 100 - Brave in the target's result block (+0x2C), written before the roll, in a preview and in the AI's trials too; there no dice are thrown and the reaction does not come.
- V: for 448 and 450 a figure of 0 (Brave 100) skips the roll: the reaction comes.
- V: in a trial run the other eight pass without a roll, but for 445, which is left out.

## Open questions

None recorded.
