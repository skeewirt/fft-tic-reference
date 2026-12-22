# BattleMain_MarkPanelChanged

- **Address:** `0x1401014A8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMain_MarkPanelChanged(void *agent, int which)`
- **Callers:** sub_1400E577C
- **Callees:** sub_1400F6148

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks a side's unit panel as changed, so that the next frame fills it.

## Behavior

- V: sets the byte at +66673 + side of the battle screen (agent +64); side 1 for which 0, 2 and 3, side 0 for everything else.
- V: which 4, outside battle states 23 and 25, with the same unit slot in both views (+65652 and +65864), also takes three components' focus or marks off (sub_1400F6148 with -1).

## State touched

- Calls: [sub_1400F6148](sub_1400F6148.md)

## Open questions

? what the values of which name; ? what sub_1400F6148 does with -1.
