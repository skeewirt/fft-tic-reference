# StockTown22Entry11WritesVariable0

- **Kind:** observed behaviour
- **Scope:** engine (EnhancedWorldEvent, stock data)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SettlementAction_Op31](../functions/SettlementAction_Op31.md), [WorldMap_RunSettlementActions](../functions/WorldMap_RunSettlementActions.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The stock entry 11 of town 22 (opcode 31 with values [0]) makes the callers that act on mask 64 write event variable 0 = 0 whenever it is reached.

## Behavior

- V: SettlementAction_Op31 stores word 0 = 0 and word 1 from the row; the mask-64 callers call EventVar_Write(CC[0], D0).

## Open questions

? whether the write has any visible effect.
