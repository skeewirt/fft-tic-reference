# PackFile_OpenLanguagePack

- **Address:** `0x14009494C`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `void PackFile_OpenLanguagePack(PackFile *pack)`
- **Callers:** PackFile_OpenStep
- **Callees:** sub_140029104, sub_140026F1C, ResourceHandle_ResolvedPath, sub_140073810, sub_140037CA4, Resource_AcquireHandle, StringHandle_Release

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the language pack that belongs to a pack just opened (`0004.en.pac` for `0004.pac`).

## Behavior

- V: takes the pack's requested name and puts the language of its key (low 4 bits of the key's last byte) before the ending, in the folder the pack itself was found in.
- V: when that file is not there and the language is not English, the English name is tried.
- V: when a file is there it is acquired as a resource of its own, with the pack's own load priority, and the handle goes to pack +280; else +280 stays empty and nothing is reported.
- V: names inside a pack carry no language, so of two mounted language packs with the same file one hides the other: only one language of a pack is ever open.

## State touched

- Calls: [ResourceHandle_ResolvedPath](ResourceHandle_ResolvedPath.md), [Resource_AcquireHandle](Resource_AcquireHandle.md), [StringHandle_Release](StringHandle_Release.md)

## Referenced by

- Called by: [PackFile_OpenStep](PackFile_OpenStep.md)

## Notes

The handle's name holds the language, so ResourceHandle_FinishLoad marks it as localized and a change of the text language loads it again (ResourceManager_FollowLanguage).

## Open questions

None recorded.
