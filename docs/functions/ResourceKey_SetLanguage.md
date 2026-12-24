# ResourceKey_SetLanguage

- **Address:** `0x14009214C`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `void ResourceKey_SetLanguage(ResourceManager *mgr, ResourceKey *key)`
- **Callers:** ResourceManager_FollowLanguage, sub_140091D64, sub_14009322C, sub_1400945F4
- **Callees:** strncmp

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the text language into a resource key.

## Behavior

- V: the low four bits of the key's byte +23 are the language; the upper four stay.
- V: the language is g_LanguageInfo +8, English before the record exists.
- V: the list at mgr +40 holds path prefixes with a function of their own (node +48 the prefix, +56 its length, +16 the function, +24 its argument): the first prefix the key's path (+8) begins with decides, and the function's answer is the language of that key.

## Referenced by

- Called by: [ResourceManager_FollowLanguage](ResourceManager_FollowLanguage.md)

## Open questions

? which prefixes are registered.
