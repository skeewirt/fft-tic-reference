# NxdDataEventIdRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 44 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.event_id table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="message_group"></a>`0x4` | message_group | `int32` | V | Read in the code: Groups events for loading their message text: events with the same value form one group, and when an event of a group is loaded the message resources of every event in the group are opened; -1 = in no group (only the event's own resource is opened). Observed in the stock rows: -1 to 485, 62 distinct values. |
| <a id="unknown08"></a>`0x8` | unknown08 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="link"></a>`0x10` | link | `union {int32 kind; int32 id}` | M | Measured over every stock row: Typed references (table:row). Observed in the stock rows: 146 distinct values. |
| <a id="sead_state_parameter"></a>`0x18` | sead_state_parameter | `int32` | M | Measured over every stock row: Every value is a key of nxd.SeadStateParameter. Observed in the stock rows: 0 to 11, 12 distinct values. |
| <a id="skip_fixup"></a>`0x1C` | skip_fixup | `int32` | V | Read in the code: A fix-up applied when the event is skipped, outside a Chronicle replay: 1 = at the first script instruction run while the skip is active, the interpreter runs a built-in staging sequence (places event units 23, 131, 2, 52, 133, 132 with fixed modes, flags units 134..138, waits 96 frames); 2 = when the scene starts during the skip with no music carried over from the previous scene, music slot 1's track is forced to 12. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="skippable"></a>`0x20` | skippable | `uint8` | V | Read in the code: Non-zero arms the event for skipping when it is loaded, so the pause overlay offers Skip. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="skip_no_reset"></a>`0x21` | skip_no_reset | `uint8` | V | Read in the code: Non-zero: taking a skip of this event does not run the reset of the event's sound slots; zero: the skip clears slot records 1 and 2 and the event sound entry list. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="keep_auto_advance"></a>`0x22` | keep_auto_advance | `uint8` | V | Read in the code: Non-zero: dialogue auto-advance that was on at the end of the previous event stays on in this event. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="keep_fast_forward"></a>`0x23` | keep_fast_forward | `uint8` | V | Read in the code: Non-zero: a fast-forward running at the end of the previous event continues in this event without a new press. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="skip_once"></a>`0x24` | skip_once | `uint8` | V | Read in the code: Non-zero: the event may be skipped only once (skip-once starts at 1 and becomes 2 after the first skip). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="ends_action"></a>`0x25` | ends_action | `uint8` | V | Read in the code: Non-zero: when this event runs as the battle message raised after a unit acted (BattleMsg_Dispatch kind 8 returns 2) and the unit has moved, the unit's action is marked done. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown26"></a>`0x26` | unknown26 | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="no_weather_sound"></a>`0x27` | no_weather_sound | `uint8` | V | Read in the code: Non-zero: the weather commands of this event start no ambient sound; zero: they start sound 0x10002 (cue 657 of sound/common/sound.sab on sound channel 12). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="no_story_prompt"></a>`0x28` | no_story_prompt | `uint8` | V | Read in the code: Non-zero: when this event is the one waiting at the location the world map cursor is on (Ramza's location), the button guide does not offer 'Progress Story' (guide 3014) and shows the location's normal footer ('Enter Settlement', guide 3009) instead. Observed in the stock rows: 0 in every row. |
| <a id="no_pause"></a>`0x29` | no_pause | `uint8` | V | Read in the code: Non-zero blocks the event pause overlay (and so skipping) for this event. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="reset_unit_motion"></a>`0x2A` | reset_unit_motion | `uint8` | V | Read in the code: Non-zero: at the start of the event every battle unit not in Crystal, KO, Undead, Jumping, Stone, Chest or Critical is put into motion 2; zero leaves the units' motions alone. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="no_turn_voice"></a>`0x2B` | no_turn_voice | `uint8` | V | Read in the code: Exactly 1: while this event is the loaded event and the battle state is 52, a unit's turn start sends no voice request; otherwise the turn start asks the unit's CharacterBattleVoiceController to speak BattleVoice line 26 (27 when the unit is in Critical, 36 in one turn-result case). Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataEventId](../tables/NxdDataEventId.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
