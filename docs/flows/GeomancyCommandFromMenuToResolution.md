# GeomancyCommandFromMenuToResolution

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the terrain command goes from the abilities menu to its effect: the menu names the terrain ability, the range preview and cost builder use it, the request is built and the resolver (or the charged release, or the AI) runs it.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [Unit_GetGeomancyAbility](../functions/Unit_GetGeomancyAbility.md) | V | Returns the terrain ability of the unit's tile (the table byte by terrain kind) only when the unit's usable Geomancy list holds it; the menu's usable check (Unit_CommandHasUsable) calls it. |
| <a id="2"></a>2 | [BUi_CommandAddonFillActionMenu](../functions/BUi_CommandAddonFillActionMenu.md) | V | Builds the abilities menu row for command 17 from the command name and the name of the terrain ability under the displayed unit. |
| <a id="3"></a>3 | [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md) | V | Reads the terrain ability for command kind 4, rejects 0x170 or more, fetches its action record and marks the range ring. |
| <a id="4"></a>4 | [BattleRange_ApplyShape](../functions/BattleRange_ApplyShape.md) | V | Reads the terrain ability from unit slot 0's record, stores it as the action block's ability word and marks the area through BattleRange_MarkArea. |
| <a id="5"></a>5 | [sub_140281488](../functions/sub_140281488.md) | V | Reads the terrain ability, takes the charge time and the performing test from its action record and sets the unit's charge state. |
| <a id="6"></a>6 | [Battle_ResolveAction](../functions/Battle_ResolveAction.md) | V | Reads the terrain ability of the caster's tile, copies its action record into the current-action block and dispatches the formula it names. |
| <a id="7"></a>7 | [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md) | V | For the pending reaction word 437 it takes the terrain ability of the unit's tile and builds a command 17 request with it. |
| <a id="8"></a>8 | [Ai_TileAllowsChosenAction](../functions/Ai_TileAllowsChosenAction.md) | V | The AI accepts a candidate tile for command kind 4 only when the tile's terrain ability equals the chosen action's ability. |

## Behavior

- V: every step reads the same table by terrain kind (see the behaviour GeomancyAbilityFollowsTheTerrainUnderTheUnit).

## Open questions

? the order in which the menu row and the range preview run for one turn is not decoded as a single sequence.
