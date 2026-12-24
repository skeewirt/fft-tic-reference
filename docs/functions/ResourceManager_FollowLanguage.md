# ResourceManager_FollowLanguage

- **Address:** `0x140093610`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `void ResourceManager_FollowLanguage(ResourceManager *mgr)`
- **Callers:** the text language's listener (sub_14009858C calls it through the listener record)
- **Callees:** ResourceKey_SetLanguage, ResourceHandle_LoadNow, sub_140095EE0, sub_140026BD4 (the error report)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads every localized file again after a change of the text language.

## Behavior

- V: walks the 512 buckets of loaded handles; a handle counts when its flag 8 (dword +92, set by ResourceHandle_FinishLoad for a localized file) is set and it is loaded (state +84 is 1, one user more is taken).
- V: it writes the language into the handle's key again (ResourceKey_SetLanguage); a handle whose number changed goes on a list.
- V: the listed packs (extension 'pac') that are mounted are loaded first, then the other files: each is unloaded (virtual +40), its state set back and ResourceHandle_LoadNow called at once, on the calling thread.
- V: so a file whose key keeps its number is not read again.

## State touched

- Calls: [ResourceKey_SetLanguage](ResourceKey_SetLanguage.md), [ResourceHandle_LoadNow](ResourceHandle_LoadNow.md)

## Referenced by

- Observed behaviours: [TextLanguage](../behaviors/TextLanguage.md)

## Open questions

None recorded.
