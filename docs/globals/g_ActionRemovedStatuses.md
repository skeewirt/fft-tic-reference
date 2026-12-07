# g_ActionRemovedStatuses

- **Kind:** global
- **Address:** `0x14186B028`
- **Type:** `battle status effects`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

uint8[5]: the stock statuses the action being resolved removes. Battle_ResolveAction, right after it copies the action's inflict row into qword_1407B07B0 (0x140309DEC), copies the row's five status bytes here when the row's flags have 0x10 (0x140309DF1..0x140309E0C). sub_14030A11C reads it: an action whose acting unit has become KO'd (+0x61 bit 0x20), petrified (+0x62 bit 0x80) or has status 31 (+0x64 bit 0x01) meanwhile is dropped unless it removes that status (a KO'd unit that is also Undead, +0x61 bit 0x10, is dropped even then). Formula_HealSwap clears the first byte (statuses 0..7, KO among them) when the target is Undead; Battle_ResultResetStatusSets clears it; sub_14030D740 saves and restores it with the formula state

## Open questions

None recorded.
