# UserSituationRowHasThreeCheckSlots

- **Kind:** observed behaviour
- **Scope:** engine (conditions)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [UserSituation_IsMet](../functions/UserSituation_IsMet.md), [UserSituation_TestCheck](../functions/UserSituation_TestCheck.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A UserSituation entry holds exactly three check slots; each slot has a check type, a subject, a second subject, two values and a blocking result. The condition holds when no entry matches all its checks.

## Behavior

- V: slot k (0..2) reads the type at row +0x08 + 4k (columns check, check_2, check_3), the subject id at +0x18 + 8k (link, link_2, link_5), the second subject id at +0x3C + 8k (link_3, link_4, link_6), the value at +0x2C + 4k (check_value..3), the value b at +0x50 + 4k (check_value_b..3) and the blocking result byte at +0x5C + k (blocking_result..3).
- V: each subject and second subject is an 8-byte union whose first half is a type that is never loaded and whose second half is the id; row +0x00 and +0x04 are not read.
- V: the values are read for types 3..11 only; a slot of type 0 ends the entry's checks as a match.
- V: a check whose result differs from the slot's blocking byte rejects the entry; an entry that matches all its slots makes the situation false; with no matching entry the situation is true.
- M: only the entry (1220, 0) uses two slots (types 8 and 8: counter 0 in 450..920 and in 950..1320, blocking bytes 0 and 0); no stock entry uses a third slot; three entries have a blocking byte of 1 (type 16).

## Open questions

None recorded.
