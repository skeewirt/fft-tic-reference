# UiPlatformFolder

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [UIButton_BindTexturePart](../functions/UIButton_BindTexturePart.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The platform value at dword_141D3B9C4 and the folder name UIButton_BindTexturePart builds the texture part path with.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="hermia"></a>0 | `hermia` |  | V | Value 0 (0x1403DC7C8..0x1403DC818). |
| <a id="prospero"></a>1 | `prospero` |  | V | Values 1 and 2. |
| <a id="nx"></a>3 | `nx` |  | V | Values 3 and 4. |
| <a id="win"></a>5 | `win` |  | V | Any value other than 0 to 4 (the id 5 stands for all of them). |

## Notes

The UIFilePathExchange rows keep six per-platform path variants per entry (win, orbis, prospero, nx, hermia, ounce); that is a separate platform numbering read from the row layout.

## Open questions

None recorded.
