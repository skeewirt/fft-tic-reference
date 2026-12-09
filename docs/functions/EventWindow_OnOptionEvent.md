# EventWindow_OnOptionEvent

- **Address:** `0x140135D18`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventWindow_OnOptionEvent(UIAgent *agent, void *window, int kind, int option)`
- **Callers:** Through its vtable (0x140711290, slot +48 of the agent's class), called by UIAddonFFTOEvent_vfunc_2
- **Callees:** EventWindow_FocusChoiceOption, sub_1401D1EAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The event agent's handler for its window's option nodes: a focus (hover or pad) or a press on option `option`.

## Behavior

- V: acts only when the window is the agent's own (agent +64 and the argument have the same id at +32).
- V: kind 1 (focus): calls EventWindow_FocusChoiceOption and stores `option` at agent +136 (the hover index EventWindow_ChoiceInput reads); kind 0 (press): the same with agent +140 (the press index); kind 0x10001 stores a word of the window's node into agent +168.
- V: for another window (agent +72, the confirm window) kind 0x10001 calls sub_1401D1EAC.
- V (seen live 2026-12-09, a call stack at GUICore_FocusNode): giving an option node the focus calls back into this handler: GUICore_FocusNode -> GUICore_SetCursorTarget -> GUIComponentCustom_CursorEnter -> GUIOwners_PostEvent -> UIAddonFFTOEvent_vfunc_2 (event 0xC) -> here (kind 1) -> EventWindow_FocusChoiceOption with the node's option index as the option, which focuses that node again.
- I: the option index is the node's number minus 100 / 200 and EventWindow_ChoiceInput adds the first option line to it, while EventWindow_FocusChoiceOption takes a text line; with the game's numbering (100 + line) the two agree only for a choice that starts on the text's first line, as all six of the game's choices do. For a choice under a question line the focus callback would land on the wrong line (seen live with the numbering changed to count from the first option: the finger went to the question line).

## State touched

- Calls: [EventWindow_FocusChoiceOption](EventWindow_FocusChoiceOption.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Referenced by

- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_140135D18.

## Open questions

None recorded.
