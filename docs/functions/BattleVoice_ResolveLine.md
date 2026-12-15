# BattleVoice_ResolveLine

- **Address:** `0x1401ECF84`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleVoice_ResolveLine(void *controller, int line)`
- **Callers:** sub_1401EC958
- **Callees:** NxdEntry_GetRow, NxdRegistry_Find, NxdTable_GetRowById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves a BattleVoice line to the cue number to play, with the three replacement rules.

## Behavior

- V: returns the row's cue (+8), or the cue of a replacement row: battle_voice (+0x10) when controller flag bit 0 is set (the speaker's VoicePattern flag), battle_voice_2 (+0x14) when bit 1 is set (patterns 100 / 101), battle_voice_3 (+0x18) when the controller's pattern id (+12) is 63.
- V (2026-12-15, C5.6): a resolved cue is a slot id in the pattern's battle unlines bank (canonical slot names: 1 btl_default_atk, 10 btl_critical_atk, 20 btl_finish_atk, 30 btl_skill_atk, 40 btl_magic_atk, 50 btl_far_atk, 60 btl_counter_atk, 70 btl_counter_buff, 80 btl_self_recovery ... 280 btl_reaction_discovery; special 1000-range mediate/ninja/bard/dancer/mime and 10000..14800 story/boss cues). The bank's Sound +5 gives the number of takes for the cue.

## State touched

- Calls: [NxdEntry_GetRow](NxdEntry_GetRow.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)

## Referenced by

- Appears in flows: [BattleVoiceLine](../flows/BattleVoiceLine.md)
- Observed behaviours: [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

Name is ours.

## Open questions

None recorded.
