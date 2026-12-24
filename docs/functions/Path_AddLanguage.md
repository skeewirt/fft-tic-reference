# Path_AddLanguage

- **Address:** `0x1400271D0`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `int Path_AddLanguage(char out[256], void *unused, const char *path, unsigned int language)`
- **Callers:** sub_14006BAA8 (the path resolver)
- **Callees:** Language_PathSuffix, sub_14002620C, sub_140026BD4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a language into a file name: 'a/b.tex' becomes 'a/b.en.tex'.

## Behavior

- V: the language's part (Language_PathSuffix) goes in front of the last dot.
- V: a number without a name, an empty path, a path of 256 characters or more and a path without a dot are an error (sub_140026BD4) and nothing is written.

## State touched

- Calls: [Language_PathSuffix](Language_PathSuffix.md), [sub_14002620C](sub_14002620C.md)

## Open questions

None recorded.
