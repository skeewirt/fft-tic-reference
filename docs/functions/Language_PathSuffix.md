# Language_PathSuffix

- **Address:** `0x140026EB4`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `const char *Language_PathSuffix(int language)`
- **Callers:** Path_AddLanguage, sub_140026F1C, sub_140027A50
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The file name part of a language.

## Behavior

- V: 0 '.ja', 1 '.en', 2 '.fr', 3 '.de', 4 '.cs', 5 '.ct', 6 '.ko'; any other number gives no name (null).

## Referenced by

- Called by: [Path_AddLanguage](Path_AddLanguage.md)

## Open questions

None recorded.
