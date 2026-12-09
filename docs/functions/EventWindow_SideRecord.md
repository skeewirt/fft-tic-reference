# EventWindow_SideRecord

- **Address:** `0x14013AAC8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *EventWindow_SideRecord(void *window, int side, int size)`
- **Callers:** EventWindow_FocusChoiceOption, sub_140136D30, sub_1401389C4, sub_140139354, sub_14013946C, sub_140139670, sub_1401397F4, sub_140139840, UIAddonFFTOEvent_vfunc_14
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns one of the six 152-byte node records of the event window: one per balloon side and window size.

## Behavior

- V: side 1 gives the records at window +656, +808, +960; any other side those at +128, +280, +432.
- V: size 1 picks the second of the three, size 2 the third, any other value the first.
- I: each record holds the node pointers EventWindow_BindNodes fills for one balloon layout (text components, their text nodes and option nodes).

## Referenced by

- Called by: [EventWindow_FocusChoiceOption](EventWindow_FocusChoiceOption.md), [EventWindow_LayoutBalloon](EventWindow_LayoutBalloon.md)

## Notes

Was sub_14013AAC8.

## Open questions

None recorded.
