# WorldMapWalkAlongARoad

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the figure walks a road: a stretch is loaded, the step counter runs to its length, the next stretch is loaded, the last one ends the walk.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 load"></a>1 load | [WorldWalk_StartSegment](../functions/WorldWalk_StartSegment.md) | V | Loads end points, heading and length of one stretch for either direction. |
| <a id="2 step"></a>2 step | [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md) | V | Each frame with the map screen hidden adds 1 to the counter; the position is the linear interpolation between the end points; with the screen shown the screen's own route walker drives it. |
| <a id="3 present"></a>3 present | [WorldWalk_UpdateFigure](../functions/WorldWalk_UpdateFigure.md) | V | Rounds the heading to eight directions for the figure's animation and rotates the position to the drawn position. |
| <a id="4 next or end"></a>4 next or end | [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md) | V | At the length the segment index grows: a next stretch is loaded, or the walk ends (event variable 49 = the destination, settlement events, sortie, encounter roll). |

## Behavior

- V: a stretch's length is a 32-bit value; the stock rows keep the high half at 0.

## Open questions

None recorded.
