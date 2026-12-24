# Language_SetText

- **Address:** `0x140028874`
- **Area:** [Application and startup](../areas/app-startup.md)
- **Prototype:** `void Language_SetText(LanguageManager *mgr, int language)`
- **Callers:** Language_ApplySupported, sub_1400286EC, sub_1401E7EF8 (the start-up task, with the saved setting)
- **Callees:** the listeners

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes a number the text language and tells every listener.

## Behavior

- V: when the number is the one at mgr +8 it does nothing: no listener is called.
- V: else it stores the number at +8 and walks the list at +56; for each node it calls the function at node +16 with (node +24, node +32, pointer to the voice language mgr +12, pointer to the text language mgr +8).
- V: it does not check the number against the supported list (Language_ApplySupported does).
- V: two listeners exist: the resource manager's (ResourceManager_FollowLanguage) and the GUI core's (registered in GUICore_Ctor).
- V (seen live 2026-12-24): after a change in General Options the menus show the new language in the same screen, without a restart.

## Referenced by

- Called by: [Language_ApplySupported](Language_ApplySupported.md)
- Observed behaviours: [TextLanguage](../behaviors/TextLanguage.md)

## Notes

The numbers: 0 Japanese, 1 English, 2 French, 3 German, 4 Simplified Chinese, 5 Traditional Chinese, 6 Korean.

## Open questions

None recorded.
