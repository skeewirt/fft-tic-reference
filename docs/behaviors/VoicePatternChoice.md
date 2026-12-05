# VoicePatternChoice

- **Kind:** observed behaviour
- **Scope:** engine (Job, CharaName, VoicePatternSituation, VoicePattern)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_GetVoicePatternId](../functions/Unit_GetVoicePatternId.md), [CharaName_GetVoicePattern](../functions/CharaName_GetVoicePattern.md), [VoicePatternSituation_Resolve](../functions/VoicePatternSituation_Resolve.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the game chooses the voice pattern of a unit: the job's pattern first, else the character's, which is either direct or the first met row of a situation set.

## Behavior

- V: the Job row's voice_pattern (+0x1C) wins when it is non-zero; it is skipped for CharaName ids 115, 117 and 118 unless the job is 0x82.
- V: otherwise the CharaName row's id record (+0xC) decides: kind 124 -> the id at +0x10 is the pattern; kind 247 -> the id names a VoicePatternSituation set.
- V: Unit_GetVoicePatternId walks that set from the LAST row down: with its third argument non-zero, a row whose byte +0x10 is set is returned at once (its +0xC); otherwise the first row down whose user_situation is met gives the pattern.
- V: CharaName_GetVoicePattern (a different reader) walks the set from the FIRST row and ignores the +0x10 byte.
- V: a VoicePatternSituation row is 20 bytes (the +0x10 byte is the fifth field, followed by padding); stock values: 1 on two rows, 0 elsewhere.

## Open questions

? what the third argument of Unit_GetVoicePatternId means to its callers.
