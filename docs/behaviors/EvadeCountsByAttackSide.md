# EvadeCountsByAttackSide

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [Formula_LoadEvadeBytes](../functions/Formula_LoadEvadeBytes.md), [Formula_EvadeByAttackSide](../functions/Formula_EvadeByAttackSide.md), [Formula_EvadeRoll](../functions/Formula_EvadeRoll.md), [Formula_AdjustEvadeForTargetStatus](../functions/Formula_AdjustEvadeForTargetStatus.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A physical hit rolls against up to four evade bytes of the target: the accessory's, one per hand (a shield, or a weapon's parry) and the job's (+0x4B). From the side the job's byte does not count; from behind only the accessory's does.

## Behavior

- V (code read): Formula_LoadEvadeBytes fills the four bytes at 0x1407B0781 (a monster gets only the job's), Formula_EvadeByAttackSide classifies the side (byte 0x1407B0785) and clears bytes, Formula_AdjustEvadeForTargetStatus clears all four for Readying, Performing, Confusion, Stop, Sleep and Disable, and Formula_EvadeRoll rolls each in turn.
- I: the front hit chances seen in play (62 / 80 / 82 %) and 100 % from the side were the targets' own evade bytes (Squires and Chemists with no shield have only the job's).

## Open questions

None recorded.
