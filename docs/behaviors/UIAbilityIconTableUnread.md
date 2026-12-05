# UIAbilityIconTableUnread

- **Kind:** observed behaviour
- **Scope:** engine (UIAbilityIcon table 31)
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UIAbilityIcon table has no reader in the executable.

## Behavior

- V: no call site of the table lookup or of any table wrapper resolves to id 31, no cache global exists, and the table name is not in the image; both columns stay unknown.

## Open questions

None recorded.
