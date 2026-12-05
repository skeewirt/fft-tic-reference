# BattleVoice_PickAbilityLineByVoiceSet

- **Address:** `0x1401ED9A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleVoice_PickAbilityLineByVoiceSet(void *controller, void *request)`
- **Callers:** BattleVoice_SpeakAbility
- **Callees:** NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks which element of an ability's battle_voices list to use from the speaker's voice set.

## Behavior

- V: a count of 0 -> 0; v7 = object +12 (the speaker's voice set); ability 154: v7 1 or 2 -> element 1, v7 17 -> element 2, else element 0; ability 229: v7 74 -> element 1; ability 350: v7 74 -> element 0, v7 75 -> element 1; abilities 351..354: v7 12 -> element 1; every other case -> element 0.

## State touched

- Calls: [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Resolves registries: [AbilityVoiceLinePicks](../registries/AbilityVoiceLinePicks.md)

## Notes

The ability and voice set numbers are literal compares in the function: the picks are fixed in the code, not data.

## Open questions

None recorded.
