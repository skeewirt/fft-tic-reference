# BattleRange_MarkConeAbility

- **Address:** `0x14027F874`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleRange_MarkConeAbility(const void *action)`
- **Callers:** BattleRange_MarkArea
- **Callees:** BattleRange_MarkLine, BattleRange_SpreadCone, AbilityAction_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The area of ability 220: a cone from the acting unit toward the action's tile, as deep as the ability's range.

## Behavior

- V: BattleRange_MarkArea calls it, and then the height band again, when the action's ability word is 220, in place of the line passes.
- V: the direction is the longer axis from the unit to the action's tile (x on a tie): +x 0, -x 2, +y 6, -y 4.
- V: it marks the line that way (BattleRange_MarkLine), spreads the cone (BattleRange_SpreadCone with byte 0 of the ability's action record, its range), and then keeps only the tiles whose byte 1 was set, as BattleRange_MarkLinePasses does.
- V: it sets dword_1411A7024 to 1 first.
- V (data): ability 220 has no name in the game's text.

## State touched

- Calls: [BattleRange_MarkLine](BattleRange_MarkLine.md), [BattleRange_SpreadCone](BattleRange_SpreadCone.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)

## Referenced by

- Called by: [BattleRange_MarkArea](BattleRange_MarkArea.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md)

## Open questions

None recorded.
