# SpellLineByVoicePattern

- **Kind:** observed behaviour
- **Scope:** engine (VoicePattern, SpellMessage)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [VoicePattern_HasSpellMessage](../functions/VoicePattern_HasSpellMessage.md), [SpellMessage_Find](../functions/SpellMessage_Find.md), [SpokenAbilityLine](../flows/SpokenAbilityLine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit speaks a line when it starts an ability only if its voice pattern row has the ability_speech byte set and a SpellMessage row exists for the ability.

## Behavior

- V: the ability_speech byte is VoicePattern +0x15; without it no kind-5 message is sent.
- V: the line is the SpellMessage row's label (+0x8, a ScionLabels key); a unit with no row for the ability says nothing.

## Open questions

? what the replacement lines selected by VoicePattern +0x14 sound like (only their use as replacement cues is read).
