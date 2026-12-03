# AbilityRow

- **Kind:** structure
- **Area:** [Job data](../areas/job-data.md)
- **Size:** 88 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 88-byte display row of an ability or a job command (name, id, icon, kind) as the Status screen's command preview and its job command window keep them.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="name"></a>+0 | name | `char[64]` | V | The name text, copied from the ability or job command table row by AbilityRow_FillFromKey (at most 63 characters). |
| <a id="id"></a>+64 | id | `int32` | V | The ability id (or job command id), widened from the key's 16-bit word with its sign. |
| <a id="table_word"></a>+68 | table_word | `uint32` | V | The table row's dword +4 (I: the icon). |
| <a id="kind"></a>+72 | kind | `uint8` | V | The key's kind byte: 0 an ability, not 0 a job command. |
| <a id="learned"></a>+80 | learned | `uint8` | V | 1 when the list word had 0x1000 (learned), set by StatusPreview_FillAbilityRows. |
| <a id="flag_2000"></a>+81 | flag_2000 | `uint8` | V | 1 when the list word had 0x2000, set by StatusPreview_FillAbilityRows. |

## Open questions

None recorded.
