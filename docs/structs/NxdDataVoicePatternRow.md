# NxdDataVoicePatternRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.voice_pattern table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="battle_path"></a>`0x8` | battle_path | `string (int32 offset)` | V | Read in the code: The path of the speaker's battle voice bank (.sab); BattleVoice_SetPattern opens it with Resource_FindOrOpen and keeps it in the voice controller (+24), the bank whose cues the BattleVoice lines play. Observed in the stock rows: 100 distinct values, 7 empty. |
| <a id="battle_voice_group_rate"></a>`0xC` | battle_voice_group_rate | `int32` | V | Read in the code: The key of the BattleVoiceGroupRate row that gives the play chances of this speaker's battle lines. Observed in the stock rows: 0 to 5, 5 distinct values. |
| <a id="unit_path"></a>`0x10` | unit_path | `string (int32 offset)` | V | Read in the code: The path of the speaker's unit voice bank (.sab) from which the UnitVoice cues (menu and deployment lines) are played; an empty path means the pattern has no unit voice. Observed in the stock rows: 70 distinct values, 37 empty. |
| <a id="alternate_lines"></a>`0x14` | alternate_lines | `uint8` | V | Read in the code: When set, the speaker uses the replacement lines: BattleVoice lines are swapped for their battle_voice row (BattleVoice +0x10) and UnitVoice lines for the cue of the UnitVoice row named in UnitVoice +0x8. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="ability_speech"></a>`0x15` | ability_speech | `uint8` | V | Read in the code: When set, a unit of this voice pattern says its SpellMessage line (a balloon with voice) as it starts an ability; when 0 the battle message of kind 5 is never sent for it. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataVoicePattern](../tables/NxdDataVoicePattern.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
