# AbilityAuxFlags4Bits

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md), [Ai_ActionWorthOnUnit](../functions/Ai_ActionWorthOnUnit.md), [Ai_SurveyTargets](../functions/Ai_SurveyTargets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The bits of the 32-bit flag field (flags4) of an ability's auxiliary record, numbered 0..31 from byte 0. Bytes 0..2 are hints the enemy AI reads (copied into its current action record +13..+15); byte 0 bits 0..1 and byte 3 bit 0 also reach the battle result.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="helps"></a>0 | `Helps` |  | V | Meant for the user's own side: an ally goes on to the HP / MP / status tests, an enemy gives worth 2 (Ai_ActionWorthOnUnit 0x14038B6EF); the simulation weighs targets by side with it (0x14038ACC5). In battle bits 0..1 go to result byte +0x1A: value 1 gives the plain no-effect label, any other value the reason's own evade label. |
| <a id="hurts"></a>1 | `Hurts` |  | V | Meant for the other side: an enemy goes on to the tests (an enemy that absorbs the element gives worth 2), an ally gives 2 outside listed cases (0x14038B5A1..0x14038B6E1); the base of the survey's defensive-buff counts. |
| <a id="worthbydefault"></a>2 | `WorthByDefault` |  | V | Last fallback of Ai_ActionWorthOnUnit: worth 1 instead of 0 (0x14038BA8D). I: the stock rows with it are steal and break actions. |
| <a id="weightedeffect"></a>3 | `WeightedEffect` |  | V | The simulation weighs each target +3 / -4 instead of 0 / -1 (0x14038AC0C); worth 1 by default, abilities 118, 146 and 150 get a coin flip (0x14038BA14). I: stat changes. |
| <a id="addsstatuses"></a>4 | `AddsStatuses` |  | V | Adds the statuses of its status set: the add-status test of Ai_ActionWorthOnUnit (loop at 0x14038B793); required by Ai_DropUnneededStatusAction. |
| <a id="removesstatuses"></a>5 | `RemovesStatuses` |  | V | Removes them (cancel test, 0x14038B461); fills the survey's set of removable statuses (g_AiRemovableStatuses); Ai_CanRemoveStatus. |
| <a id="changesmp"></a>6 | `ChangesMp` |  | V | Helps an ally whose MP is low; hurts an enemy whose MP is above its own cheapest MP cost (0x14038B604); without bit 1 marks the user as an MP restorer (g_AiHasMpRestorer). |
| <a id="changeshp"></a>7 | `ChangesHp` |  | V | Helps an ally below half HP; hurts an enemy that is not Doomed; hitting a Confused, asleep or charmed ally counts as worth; marks the user as a healer (profile +6 bit 1). |
| <a id="voiced"></a>8 | `Voiced` |  | V | Skipped while the user is Silenced (0x14031FE8B); the AI value of Silence on a unit scales with its share of such actions (profile +12; 0x14038A8A5, 0x14038B869). |
| <a id="hamperedbyblindness"></a>9 | `HamperedByBlindness` |  | V | The AI value of Blindness on a unit scales with its share of such actions (profile +13; 0x14038A8AB); adding Blindness needs a share of at least half (0x14038B87C). |
| <a id="faithbased"></a>10 | `FaithBased` |  | V | Atheist gates in the survey, the worth test and Ai_CanRemoveStatus. |
| <a id="chancegated"></a>11 | `ChanceGated` |  | V | Considered only when the user's share of such actions (x 128, g_AiChanceGatedShare) is at least a random 0..127 (0x14038844F / 0x140388497). |
| <a id="unitortile"></a>12 | `UnitOrTile` |  | V | Can be aimed at a unit (target mode 6, the aim follows it) as well as at a tile (mode 5) (0x1403885E0, Ai_PlanUnitOrTileTargets, sub_140389554, sub_14038BF34). |
| <a id="undeadreverses"></a>13 | `UndeadReverses` |  | V | The target's Undead status swaps the help and hurt outcomes (0x14038B5C0 / 0x14038B6FD). |
| <a id="reflectable"></a>14 | `Reflectable` |  | V | Few such enemy actions make the survey drop the AI's pure Reflect actions; not used on its own user while it has Reflect; innate Reflect skip in Ai_CanRemoveStatus; routes the plan through Ai_PlanUnitPairs. |
| <a id="notargetchoice"></a>15 | `NoTargetChoice` |  | V | Evaluated at the user's own position; the simulation skips its target filters (0x14038AC87); forced for command kind 3. |
| <a id="physical"></a>16 | `Physical` |  | V | Few such enemy actions make the survey drop the AI's pure Protect actions (0x1403202E8). |
| <a id="magical"></a>17 | `Magical` |  | V | The same for Shell (0x1403202DA). |
| <a id="fulltilesearch"></a>18 | `FullTileSearch` |  | V | Bits 18..20 act as one group: any of them (mask 0x3C with bit 21, 0x140316916) gives the command entry flag 0x04, so the survey skips the self test and Ai_SearchTargetTiles tries every candidate tile. No code tells the three bits apart (stock: bit 18 only on Tri-Breath, bit 19 only on Tri-Attack). |
| <a id="fulltilesearch2"></a>19 | `FullTileSearch2` |  | V | As bit 18. |
| <a id="fulltilesearch3"></a>20 | `FullTileSearch3` |  | V | As bit 18. |
| <a id="straightlines"></a>21 | `StraightLines` |  | V | The range overlay keeps only the tiles on the centre's row or column (0x140389CC9); also part of the 0x3C group. |
| <a id="straightpath"></a>22 | `StraightPath` |  | V | Needs a unit on the tile and a clear straight segment from the user; skipped for Item at distance 1 (0x14038A1CA); forced for the Item and Throw commands (command kinds 1 and 2). |
| <a id="arcpath"></a>23 | `ArcPath` |  | V | Needs a unit on the tile and one of two clear arcs (0x14038A081). No stock aux row sets it; monster trait rows (command kinds 8 / 9 / 10) can fill it. |
| <a id="noeffectturnstoattacker"></a>24 | `NoEffectTurnsToAttacker` |  | V | Adds 0x80 to the result byte +0x1A: a target the action has no effect on (result types 1, 4, 5, 6, 7) turns toward the attacker and plays motion 24 instead of 2. |
| <a id="notreadbits25to30"></a>25 | `NotReadBits25To30` |  | V | Bits 25..30 are read by nothing (the three direct readers of byte 3 test bits 24 and 31 only; the AI copy of byte 3 is overwritten at once). Stock rows set bit 29 on 42 rows and bit 30 on 19. |
| <a id="ailoopsconsiderability"></a>31 | `AiLoopsConsiderAbility` |  | V | Lets two AI loops consider the ability: Ai_ListUnitCommands (0x140316F1D) and sub_14038BF34 (0x14038C068). |

## Behavior

- V: aux +4 / +5 / +6 are copied to g_AiCurrentAction +13 / +14 / +15; aux +7 would go to +16 but is overwritten at once in both builders, so the tests of the byte at the start of the AI action's later dword are not flags4.
- V: forced bits: command kinds 1 and 2 OR 0x40 into +15 (bit 22, 0x140320819); command kind 3 ORs 0x80 into +14 (bit 15, 0x14032072F).
- V: Battle_ResolveAction writes action block +0x1A (= unit +0x1D8) = (aux +4 & 3) | (0x80 when aux +7 bit 0 is set).

## Notes

Names are ours, from what the code does. The readers per bit were found by following every operand into g_AiCurrentAction +13..+15.

## Open questions

? how bits 18, 19 and 20 differ: no code tells them apart.
