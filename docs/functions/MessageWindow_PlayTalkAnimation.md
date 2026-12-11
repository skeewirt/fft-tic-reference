# MessageWindow_PlayTalkAnimation

- **Address:** `0x14013946C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MessageWindow_PlayTalkAnimation(void *window, int rowKey)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the speaker's talking animation on the message window's face part and applies the animation row's speed.

## Behavior

- V: finds the part 'Face' and the states 'Talk_A' and 'Talk_B' on it; when neither is playing it starts 'Talk_B'.
- V: then reads the row float at +0x14 (the speed column, 0x140139627, default 1.0 when there is no row) and stores it at +72 of every node of the list at the window's descendant slots 616..624.
- V: gated by the window object's byte +1752.
- I: node +72 is a playback speed multiplier (1.0 default); the stock values seen in the rows are 0.3 and 1.0.

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)

## Open questions

None recorded.
