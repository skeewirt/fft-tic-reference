# NxdFetchByCacheCookie

- **Kind:** observed behaviour
- **Scope:** engine (nxd table access)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [NxdRegistry_Find](../functions/NxdRegistry_Find.md), [UITable_GetRow](../functions/UITable_GetRow.md), [UITable_GetRowCount](../functions/UITable_GetRowCount.md), [UITable_GetRowByIndex](../functions/UITable_GetRowByIndex.md), [SeadEvent_Switch](../functions/SeadEvent_Switch.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Some code fetches a table by writing the table id as the low dword of the table's own cache pointer plus a constant, so a scan for calls with a literal id misses them. 129 of the 723 table-find calls use this form.

## Behavior

- V: NxdRegistry_Find (0x1403D325C) is called 723 times: 588 with a literal id, 129 in the cache-cookie form `(int)<cache global> + id` (the decompiler shows the cache pointer's low dword plus the id; the disassembly adds the id as an offset to a register just before the call, for table 99 at 0x1401D6FD2 with the call at 0x1401D6FD5), and 6 inside the six table wrappers where the id is the wrapper's own parameter.
- V: the six wrappers (0x1403DBBBC, UITable_GetRowCount 0x1403DBC20, UITable_GetRowByKey 0x1403DBC74, UITable_GetRowByKeys 0x1403DBCE4, UITable_GetRow 0x1403DBD60, UITable_GetRowByIndex 0x1403DBDF4) have 222 call sites: 218 with a literal id and 4 that resolve to a literal in their own function (307 and 308 in CreditRoll_Step, 61 in TabRow_SetSubTabs).
- V: a table's cache global is shared by every function that fetches it; 181 cache globals serve 181 of the 218 ids found, and the other 36 ids are reached only through the wrappers, which cache nothing.
- V: SeadEvent (table 99) is reached only in this form: its call passes the cache global's low dword plus 99; the earlier reader index missed it for that reason.
- I: the id operand is the cache pointer's low dword only because the pointer was just tested and found null, so that dword is 0 and the sum is the constant; the code path then caches the returned table pointer in the same global.

## Notes

The reader index was rebuilt from the data side: every find call classified (218 ids, 181 cache globals), with no unresolved call left.

## Open questions

None recorded.
