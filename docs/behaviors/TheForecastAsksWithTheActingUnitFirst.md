# TheForecastAsksWithTheActingUnitFirst

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [Zodiac_PairClass](../functions/Zodiac_PairClass.md), [MessageWindow_OpenMode1](../functions/MessageWindow_OpenMode1.md), [BattleTask_ActorForecastPanel](../functions/BattleTask_ActorForecastPanel.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Both callers of Zodiac_PairClass give the acting unit first and the target second, so a class that is not the same both ways would show the right way round in the preview.

## Behavior

- V (code read): MessageWindow_OpenMode1 (0x1402E0AAD) and BattleTask_ActorForecastPanel (0x140229EA5) load rcx with the actor's battle record and rdx with the target's, both out of the unit table 0x141853CE0.

## Open questions

None recorded.
