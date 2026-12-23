# WorldMapRoadLinesArePicturesOfOneSheet

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMapRoute_Refresh](../functions/WorldMapRoute_Refresh.md), [WorldMapRoute_SetGrey](../functions/WorldMapRoute_SetGrey.md), [WorldMapRoute_StartGrow](../functions/WorldMapRoute_StartGrow.md), [WorldMapScreen_StepRouteWalk](../functions/WorldMapScreen_StepRouteWalk.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A road line on the world map is a picture, not something the game draws from points: 52 pictures of one sheet, each a ribbon about 10 pixels wide whose colour is the map under it, lightened. The path the marker walks is separate data.

## Behavior

- V: the layout ui/ffto/worldmap/worldmap_map_all.uib holds the map picture (ui_wm_map_uitx, 3840 x 2288, at 0,0) and one picture node for each road line, named 'R_' and the route's name, with its place and size in pixels of the map picture.
- V: there are 52 such nodes. All are parts of one sheet, ui/ffto/worldmap/texture/ui_wm_route_all_uitx.tex (1280 x 1280), cut by textureparts/ui_wm_route_all_uitx.utexpt (52 parts).
- V: the line that grows when a road opens has a layout of its own, wm_route_<name>.uib (WorldMapRoadGrowsBehindAMovingMask).
- V: each line has two states in the layout's component Route, Show_<node> and Hide_<node> (opacity 1 and 0); some also have <node>_Color_Default and <node>_Color_Grayout (the picture's colour x #FFFFFF or x #5A5A5A). The pictures of the towns are drawn over the lines, the lines over the map.
- V: route 0..50 of the nxd table Route and road 0..50 of the road pointer table (0x140684980) are the same roads: town / town_2 equal the record's location a / b on all 51, and no two places have two roads.
- M: a line does not reach the place it leads to: it ends 18 pixels (median) from the middle of a plain point and about 60 from the middle of a town's picture. The middle of the picture is the Town row's map position less (8, 22) for a point and less (11, 29) for a town: the position itself is where the figure stands.
- M: the points the figure walks lie about 16 pixels right of the line and 12 below it, some 50 pixels apart. A road's length in the route search is about 0.146 of its path in pixels.
- V: the walk does not read these pictures: it follows the points of MapRouteTable (WorldMapRouteWalkFollowsMapRouteTable), so a line and its path agree only because the data was made so.
- M: a line is 10.0 to 10.8 pixels wide (median 10.2). Its opacity is about 0.8 inside, 0.74 on the outermost pixel, 0.14 one pixel outside, and 0.01 to 0.03 from there to about 8 pixels out: a faint edge of shadow.
- M: a line's colour follows the map under it (correlation 0.75 to 0.81 a channel): red = 0.47 x map + 149, green = 0.51 x map + 131, blue = 0.54 x map + 105, within about 10 of 255. So a line is tan over land and grey over sea.
- M: the shapes are arcs and S curves with a small wobble; none has a corner.

## Notes

The nxd table Route has 51 rows (ids 0 to 50) for the 52 pictures: route 19_20 is drawn as two pictures, R_19_20L and R_19_20R.

## Open questions

None recorded.
