# Town Hall

The centre of the settlement and a workplace for many roles. Protect it: losing the Town Hall restarts the town. It cannot be purchased as an extra copy or removed by the Ruler. During Fortify it fires arrows.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Provided when the town starts; not available as an extra purchase.

Command name: **`TownHall`**. Inspect an existing instance with `!bid TownHall` and `!info TownHall <BID>`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 250 Food, 250 Gold, 250 Ore, 250 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 250 |
| Placement footprint | 12 × 7 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Assigned-worker XP: **+5% per level after 1** while this station is completed.
- Arrows: **3 base damage**, plus 20% of base damage per further building level, rounded down; **3 seconds between shots** when a target is in range.
- Arrow range: **17 fine (base) units**, measured as horizontal Euclidean distance from the nearest edge of the rotated pathfinding box.
- Building-arrow kills do not give Gold or kill-objective progress. Town Hall arrows are active only during Fortify.

At level 2, maximum health is **300**. A 1 → 2 upgrade has a base price of **125 Food, 125 Gold, 125 Ore, 125 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Town Hall and Ages](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Town-Hall-and-Ages).
