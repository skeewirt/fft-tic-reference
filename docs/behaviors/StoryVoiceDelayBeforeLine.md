# StoryVoiceDelayBeforeLine

- **Kind:** observed behaviour
- **Scope:** engine (battle story lines)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BraveStoryVoice_OpenLine](../functions/BraveStoryVoice_OpenLine.md), [BraveStoryVoice_SetVoiceDelay](../functions/BraveStoryVoice_SetVoiceDelay.md), [BattleMessage_TickVoiceDelay](../functions/BattleMessage_TickVoiceDelay.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A BraveStoryVoice row delays its spoken line by a number of seconds counted down in the battle message panel.

## Behavior

- V: BraveStoryVoice_SetVoiceDelay stores the row float +0xC at the message object's +28; below about 1.2e-7 it plays the voice immediately.
- V: BattleMessage_TickVoiceDelay subtracts the frame delta from it every frame and plays the line's voice when it reaches zero.
- I: values such as 0 (at once) and 0.5 (half a second) are delays in seconds.

## Open questions

None recorded.
