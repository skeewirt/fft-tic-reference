# AchievementArrayElement

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One element of the list_entries array (AchievementArray +0x0C): a (list key, value) pair the achievement checks look up.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="list_key"></a>`0x0` | list_key | `uint16` | V | List key compared with the caller's (81 and 83 seen at the call sites). |
| <a id="value"></a>`0x4` | value | `int32` | V | Value compared with the caller's (10..245 in the rows). |

## Behavior

- V: AchievementArray_FindListEntry returns the element's index on a match of both fields.

## Referenced by

- Observed behaviours: [AchievementArrayChecksMarkLists](../behaviors/AchievementArrayChecksMarkLists.md)

## Open questions

? what the list keys and the value space stand for.
