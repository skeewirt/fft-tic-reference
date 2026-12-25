# AKoCountdownOf255

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BTurn_OnTurnStartStatus](../functions/BTurn_OnTurnStartStatus.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A KO'd unit's counter (+7) is counted down at each of its turn starts whatever its value: 255 is no special value to the countdown. The units that never become a crystal or a chest are the ones its flag test leaves out (+5 bit 0x04, +6 bits 0x01 and 0x08).

## Behavior

- V (code read): a KO'd unit with Reraise that is not Undead is raised first and is not counted.
- V (code read): 255 draws no number over the body, and the AI's worth test and its planner of unit pairs take such a body as one that stays for ever.
- V (code read): at 0 the function writes the unit's result block (+0x1BE): Crystal is +29 bit 0x40, Chest +30 bit 0x01, both with kind +39 = 8 and the answer 1; an Undead unit that gets up has a heal at +8, KO among the statuses taken off (+34 bit 0x20), kinds 0x48 and the answer 2.

## Open questions

None recorded.
