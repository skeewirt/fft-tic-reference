# JournalPanel_Tick

- **Address:** `0x140169404`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JournalPanel_Tick(void *panel)`
- **Callers:** not recorded
- **Callees:** EventViewer_StartReplay, sub_1400FB3B0, WorldMenu_SetFade

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The replay panel's state steps.

## Behavior

- V: state 1: pauses input, closes the list, sub_1400FB3B0(-2), hides the guide, WorldMenu_SetFade(7), then state 2.
- V: state 2, after the fade: EventViewer_StartReplay(panel +112, +126); dword_142FF9F4C = +116; +127 = 1; state 3.
- V (seen live 2026-12-09): on the Events screen, writing an event number to screen +112 and +116, 0 to +126 and then 1 to +124 replays that event through these steps, whatever entry the list shows (event 43, and a number past 560 whose script file exists); the replay returns to the Events screen.

## State touched

- Calls: [EventViewer_StartReplay](EventViewer_StartReplay.md), [WorldMenu_SetFade](WorldMenu_SetFade.md)

## Referenced by

- Appears in flows: [ChronicleEventReplay](../flows/ChronicleEventReplay.md)

## Open questions

None recorded.
