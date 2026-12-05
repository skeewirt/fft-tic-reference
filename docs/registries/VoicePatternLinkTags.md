# VoicePatternLinkTags

- **Kind:** registry
- **Area:** [Unit data](../areas/unit-data.md)
- **Resolved by:** [VoicePatternSituation_Resolve](../functions/VoicePatternSituation_Resolve.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tags of the typed reference in CharaName's link column (VoicePatternSituation_Resolve).

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="voicepatternid"></a>124 | `VoicePatternId` |  | V | The key is the voice pattern id itself. |
| <a id="voicepatternsituationkey"></a>247 | `VoicePatternSituationKey` |  | V | The key names VoicePatternSituation rows (key, n): the first whose user_situation is met gives its voice_pattern. |

## Behavior

- V: any other tag gives 0.

## Open questions

None recorded.
