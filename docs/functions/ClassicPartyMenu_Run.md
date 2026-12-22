# ClassicPartyMenu_Run

- **Address:** `0x14033E4C4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long ClassicPartyMenu_Run(int unit)`
- **Callers:** a menu scene task
- **Callees:** Inventory_RebuildOrders, Unit_ReloadFromJobRow, sub_14033E038, sub_1403972C0, sub_1403957E4, sub_14028531C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame driver of the legacy party menu: prepares the shared header state and runs the handler of the current mode.

## Behavior

- V: on mode 0 (first call) rebuilds the inventory orders, loads the page art and sets mode 1; otherwise keeps the mode.
- V: sets the header geometry words (two sets depending on a state flag), then calls the handler of the mode from the 6-slot mode table (0x140684918).
- V: while the screen is open it returns a pointer. On its last frame (mode byte 0x140D4090E = 0xFF) it compares the selected party unit's five equipment words (menu record +84..+92) with the five words at 0x140D40468, which sub_140210214 copied when the screen opened. When one differs it calls sub_14028531C, which writes the words into the unit's battle record and its save record and rebuilds the unit.
- V: then it clamps HP and MP to their maxima, rebuilds the unit's statuses and stats (Unit_BuildInnateStatuses) in both cases, and returns 1 when a word differed, 0 when none did. Its caller (0x140239D9D) keeps the answer in 0x142FEC560 and clears the state 0x140D40850.
- V (seen live 2026-12-21): this is the screen Reequip opens in a battle. Closed with a word changed the unit has acted; closed with nothing changed it has not.

## State touched

- Calls: [Inventory_RebuildOrders](Inventory_RebuildOrders.md), [sub_14033E038](sub_14033E038.md), [sub_14028531C](sub_14028531C.md)

## Open questions

?: the modes other than 1.
