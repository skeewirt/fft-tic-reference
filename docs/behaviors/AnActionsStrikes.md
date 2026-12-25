# AnActionsStrikes

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattlePreview_BuildAction](../functions/BattlePreview_BuildAction.md), [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md), [BattleAct_EndStep](../functions/BattleAct_EndStep.md), [Action_SetWeaponItem](../functions/Action_SetWeaponItem.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How many times an action strikes: BattlePreview_BuildAction writes the count into the strike block, and the battle runs the whole action once per strike.

## Behavior

- V: the strike block 0x1407B0760: +1 the target being resolved, +2 the count, +3 the strike's index from 0, +4 and +6 the right and the left weapon.
- V: the count is 1 but for: formulas 30 and 31 (a weighted random number, thrown only outside a trial), 94 (X + 1), 106 (4), and a weapon attack with Dual Wield and two weapons or two empty hands (2).
- V: at a count of 2 or less the strikes use +4, then +6; above 2 every one uses +4.
- V: each strike builds its result anew, target list included; an ability aimed at random tiles picks a tile each time.
- V: BattleAct_EndStep drops what is left when the user's +0x15C has bit 0x04.
- V: the AI's trial runs every strike; the attack preview shows the first.

## Open questions

None recorded.
