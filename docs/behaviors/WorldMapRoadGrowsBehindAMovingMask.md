# WorldMapRoadGrowsBehindAMovingMask

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMapRoute_StartGrow](../functions/WorldMapRoute_StartGrow.md), [WorldMapRouteGrow_OnState](../functions/WorldMapRouteGrow_OnState.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

When a road opens on the world map, its line is uncovered by a rectangle that slides along it for 60 frames; the layout file of each road says where the rectangle starts and ends and how it is turned.

## Behavior

- V: wm_route_<name>.uib has four components: Widget (1920 x 1080), Position (3840 x 2160, one node Route at the line's place on the map), Route (the line's picture Image00 and the mask MaskNode) and RouteMask (256 x 256: a soft edge Rect01 on top of a solid Rect00).
- V: the mask shows the picture where it lies over it. The states of the component Route move it (animation track 5002, a place) and hold its turn (track 5005, radians, clockwise); its soft upper edge leads.
- V: 46 layouts grow only: their state Show slides the mask, their Hide makes the picture vanish at once. Five also close by the mask and have a pair for each way (05_11, 13_14, 17_18, 17_21 and 18_19: Show_05_11, Show_11_05 and their Hide); the Route row's state_suffix and state_suffix_2 name the pair for each direction.
- V: a component's header holds the size it is drawn in (dwords +4 and +8), and a node that shows the component stretches it from that size to the node's own. In every growing line the component Route, its picture and the node in Position have one size. Seen live: with two different sizes the line is drawn stretched and out of its place.
- V: one road is animated at a time; the next action of the map waits until the step (MenuCtl_Entry53) has ended.

## Open questions

None recorded.
