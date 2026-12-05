# ContinuousBattleConfirmScreen

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the continuous-battle confirm screen is started from an event, shown, driven by input and left.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [ContinuousBattle_Begin](../functions/ContinuousBattle_Begin.md) | V | Reads the event's ContinuousSortieConfirm row, switches the battle agent to mode 9 and attaches the 1040-byte addon. |
| <a id="2"></a>2 | [ContinuousBattle_PickRow](../functions/ContinuousBattle_PickRow.md) | V | Picks the first sub-row whose user situation holds, keeps it at addon +976 and loads layout 123. |
| <a id="3"></a>3 | [ContinuousConfirm_OnReady](../functions/ContinuousConfirm_OnReady.md) | V | Layout-ready event: sets the screen up; the first time it also shows it and starts the music transition. |
| <a id="4"></a>4 | [ContinuousConfirm_Setup](../functions/ContinuousConfirm_Setup.md) | V | Titles, buttons, map timeline, background part and the point states. |
| <a id="5"></a>5 | [ContinuousConfirm_OnInput](../functions/ContinuousConfirm_OnInput.md) | V | Cursor moves show a point or the stay state; a confirm on a battle button goes on, on the save button the screen fades. |
| <a id="6"></a>6 | [ContinuousConfirm_OnConfirm](../functions/ContinuousConfirm_OnConfirm.md) | V | The buttons hide and the map movement of the chosen button starts. |
| <a id="7"></a>7 | [ContinuousConfirm_OnMoveWait](../functions/ContinuousConfirm_OnMoveWait.md) | V | Each frame while the marker moves; at its end the marker is placed and the screen state becomes 8. |
| <a id="8"></a>8 | [ContinuousConfirm_OnUpdate](../functions/ContinuousConfirm_OnUpdate.md) | V | Screen update; on leaving it ends the music transition. |

## Notes

The state numbers of the screen object (+64) are not decoded.

## Open questions

? the meaning of the screen states 0..18.
