# Language_ApplySupported

- **Address:** `0x14002BCE0`
- **Area:** [Application and startup](../areas/app-startup.md)
- **Prototype:** `int Language_ApplySupported(void *unused, int language)`
- **Callers:** UIAddonFFTOConfig_Update (0x14018A2A3: the choice made in the options), sub_14002AA60, sub_1401B5444
- **Callees:** Language_SetText

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes a number the text language when the game supports it; returns the number that is used.

## Behavior

- V: the supported numbers are the vector of dwords from g_LanguageInfo +24 to +32.
- V: a number that is in it is used; else the current language when that is in it; else the first of the vector.
- V: calls Language_SetText with the result and returns it. The first argument is not read.

## State touched

- Calls: [Language_SetText](Language_SetText.md)

## Referenced by

- Observed behaviours: [TextLanguage](../behaviors/TextLanguage.md)

## Open questions

None recorded.
