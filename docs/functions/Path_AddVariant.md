# Path_AddVariant

- **Address:** `0x1400277E0`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `int Path_AddVariant(char out[256], void *unused, const char *path, int variant)`
- **Callers:** sub_14006BAA8 (the path resolver)
- **Callees:** sub_14002620C, sub_140026BD4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a file's variant into its name: '.h' for 0, '.l' for 1.

## Behavior

- V: the two letters go in front of the last dot, as Path_AddLanguage does; any other variant writes nothing and returns 0.
- V: the same errors as Path_AddLanguage.

## State touched

- Calls: [sub_14002620C](sub_14002620C.md)

## Open questions

? what the two variants are (I: a high and a low version of a file).
