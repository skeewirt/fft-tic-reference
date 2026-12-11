# BattleMessage_TickVoiceDelay

- **Address:** `0x1401627B8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleMessage_TickVoiceDelay(void *panel, float dt)`
- **Callers:** (called through a vtable)
- **Callees:** PanzerText_PlayLineVoice, UIState_EndTransition, sub_1400ECD74, sub_140162F00, sub_140163680, sub_14016378C, sub_1401642EC, sub_1401D79EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of the battle message panel: counts down the voice delay and plays the line's voice when it runs out (the rest of the step drives the panel's fade states).

## Behavior

- V: when qword_143CD9E48 + 28 is above 0 the frame delta is subtracted; when it falls below about 1.2e-7 it is set to 0, sub_1401D79EC runs and PanzerText_PlayLineVoice is called for the message object's line (+44).
- V: the remaining part runs the panel's fade bits (+72 bits 0x08, 0x10, 0x20) against the fade state global, ends the transition through UIState_EndTransition and calls sub_1401642EC.
- I: so the BraveStoryVoice column voice_delay is a delay in seconds before the voice.

## State touched

- Calls: [PanzerText_PlayLineVoice](PanzerText_PlayLineVoice.md), [UIState_EndTransition](UIState_EndTransition.md)

## Referenced by

- Observed behaviours: [StoryVoiceDelayBeforeLine](../behaviors/StoryVoiceDelayBeforeLine.md)

## Notes

Name is ours. Only the delay part was read in detail.

## Open questions

None recorded.
