# AbilityVoiceLinePicks

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [BattleVoice_PickAbilityLineByVoiceSet](../functions/BattleVoice_PickAbilityLineByVoiceSet.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The abilities whose voice line is chosen by the speaker's voice set (BattleVoice_PickAbilityLineByVoiceSet): the element of the Ability battle_voices list used for each voice set.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="ability154"></a>154 | `Ability154` |  | V | Voice set 1 or 2 -> element 1; voice set 17 -> element 2; others -> element 0. |
| <a id="ability229"></a>229 | `Ability229` |  | V | Voice set 74 -> element 1; others -> element 0. |
| <a id="ability350"></a>350 | `Ability350` |  | V | Voice set 74 -> element 0; voice set 75 -> element 1; others -> element 0. |
| <a id="abilities351to354"></a>351 | `Abilities351To354` |  | V | Ids 351..354: voice set 12 -> element 1; others -> element 0. |

## Behavior

- V: for any other ability the element is 0 (an empty list gives 0).

## Notes

The voice set is the speaker's object +12; the numbers are literals in the function.

## Open questions

None recorded.
