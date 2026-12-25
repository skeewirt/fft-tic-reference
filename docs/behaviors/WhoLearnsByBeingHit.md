# WhoLearnsByBeingHit

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_14030CD08](../functions/sub_14030CD08.md), [Job_ReadLearnedBitsForBattle](../functions/Job_ReadLearnedBitsForBattle.md), [Rng_Percent](../functions/Rng_Percent.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

After an action whose ability can be learned by being hit (aux flag 0x20), the first unit in slot order that can learn it and passes its roll is offered it.

## Behavior

- V (code read): sub_14030CD08(attacker, out ability) goes over the 21 battle records but the attacker's; a candidate has +0x1BB bit 0x02 (hit by the action), is no monster and holds no status of group 4.
- V (code read): only the unit's first command (+0x12) and its current job's learned bits are looked at; the second command (+0x13) never is. Every slot of the command that holds the ability and is not learned rolls Rng_Percent(100, the ability's learn percent).
- V (code read): command 26 (Ramza's) never learns ability 154 this way.
- V (code read): Job_ReadLearnedBitsForBattle reads the first command again and marks every slot of it that holds the ability; command 0 holds none.

## Open questions

None recorded.
