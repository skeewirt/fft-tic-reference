# Input_PauseFor

- **Address:** `0x1400F1C5C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Input_PauseFor(float seconds)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the input module ignore input for a time.

## Behavior

- I: the confirm close pauses it for 0.1 s after a choice.

## Referenced by

- Called by: [Battle_TimelineFocusCamera](Battle_TimelineFocusCamera.md), [BgmMode_ToggleTitleLanguage](BgmMode_ToggleTitleLanguage.md), [BookShelf_OnAction](BookShelf_OnAction.md), [ConfigMenu_OnDefaultsConfirm](ConfigMenu_OnDefaultsConfirm.md), [Guide_QueueAutoShow](Guide_QueueAutoShow.md), [NovelScreen_OnAction](NovelScreen_OnAction.md), [TavernTop_OnInput](TavernTop_OnInput.md), [UILauncher_Update](UILauncher_Update.md)

## Open questions

None recorded.
