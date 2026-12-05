# EventIdFlagColumns

- **Kind:** observed behaviour
- **Scope:** engine (EventId table)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventIdDatabase_Build](../functions/EventIdDatabase_Build.md), [ScenarioText_LoadForEvent](../functions/ScenarioText_LoadForEvent.md), [EventScript_Run](../functions/EventScript_Run.md), [Scene_StartMusic](../functions/Scene_StartMusic.md), [EventCmd_Weather](../functions/EventCmd_Weather.md), [WorldMap_GuideKeyForCursor](../functions/WorldMap_GuideKeyForCursor.md), [BattleTurn_BuildStartVoice](../functions/BattleTurn_BuildStartVoice.md), [EventSound_SetStateParameter](../functions/EventSound_SetStateParameter.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The read EventId columns and what the code does with them: message_group (message loading), skip_fixup (a fix-up of a skipped event), no_weather_sound, no_story_prompt, no_turn_voice, sead_state_parameter.

## Behavior

- V: message_group (+0x4): -1 = ungrouped; events sharing a value form one group whose message resources are loaded together (EventIdDatabase_Build, ScenarioText_LoadForEvent).
- V: skip_fixup (+0x1C): 1 (stock: event 6) makes EventScript_Run run a fixed staging sequence at the first instruction run during a skip; 2 (stock: event 3) makes Scene_StartMusic start track 12 on a skipped scene start; neither outside a Chronicle replay.
- V: no_weather_sound (+0x27, stock: events 51 and 53): non-zero silences the weather command's ambient sound.
- V: no_story_prompt (+0x28, 0 on every stock row): non-zero makes the waiting event at Ramza's location count as state 2 instead of 1, so the footer does not say 'Progress Story'.
- V: no_turn_voice (+0x2B, exactly 1): in battle state 52 with this event loaded, a unit's turn start has no voice.
- V: sead_state_parameter (+0x18): in battle state 52 the loaded event's value is passed to the sound state parameter (1 when the row is missing).
- V: the columns at +0x0, +0x26, +0x8 and +0xC are not read.

## Open questions

? what sound cue 657 is.
