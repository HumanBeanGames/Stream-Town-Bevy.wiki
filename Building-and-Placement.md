# Building and placement

Buildings use the town's shared resources. Start with `!buildings` for unlocked types and `!cost <BuildingName>` for the current price and researched maximum level.

## Place one building

1. Type `!build House` to create a preview. Your first preview starts at the centre of the current camera view; after a successful build, previews start at your last placement.
2. Move it with `!up`, `!down`, `!left`, `!right`, or `!move right 2`.
3. Use `!rotate` for a quarter turn and `!center` to move the preview to the centre of the current camera view.
4. Type `!confirm` to pay and place a valid construction site, or `!cancel` to abandon it.

Placement movement uses **one base unit per step**. Each building has its own footprint; larger buildings need more space. The preview shows whether the entire footprint fits. Rotation keeps the same placement anchor. An idle preview expires after 60 seconds.

Leave routes for citizens and enough space around working buildings. A model's visible roof is not a reliable measure of its full placement clearance. Staff and the Ruler can use `!floorplan` to reveal occupied placement space, or `!pathfinding` to reveal blocked movement space for ten seconds.

## Walls and paths

After `!build Wall` or `!build Path`, use `!beginplace` to anchor the start, move the other end, then `!confirm` to construct the line. `!cancel` abandons it. `!endplace` can freeze the endpoint before confirmation but is optional.

Wall lines are straight and orthogonal. A wall segment is three base units long; the first anchor can be placed on any base unit, while line endpoints advance by whole segment lengths. This is a property of the wall's size, not a three-unit placement grid for every building.

Paths can turn and find a route around obstacles. `!build thickpath` makes a three-base-unit-wide path: its centre line must fit, while blocked side sections are skipped. Existing Path coverage is skipped. Paths are walkable, follow the terrain and do not consume building capacity. Each placed base-unit section costs **150 Wood and 130 Ore** before reductions.

Completed Paths give **5% movement speed per Path level** to citizens using them: 5% at level 1, 10% at level 2, and so on. Citizens can choose a faster surfaced route even if it is slightly longer.

## Gates, orientation and existing buildings

Use `Gate` in commands for the gatehouse. Gates let citizens through the wall while obstructing enemies. Walls and Gates connect and orient from their neighbours. Keep their crossings aligned with the routes you want citizens to use.

`!bid House` lists the current House numbers. `!info House 2` inspects one instance. BIDs are specific to a building type: House 2 and Tower 2 are different buildings. Recheck IDs after removals.

`!rotatebuilding <BuildingName> <BID>` rotates an existing building with a square footprint. The Ruler can use `!remove <BuildingName> <BID>` to remove a building; the Town Hall cannot be removed this way.

See [Building Levels and Costs](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs) and [the building directory](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings).
