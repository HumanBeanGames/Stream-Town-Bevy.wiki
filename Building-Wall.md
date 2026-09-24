# Wall

Blocks routes to protect the town. Leave Gates for citizen access and plan the direction of straight wall lines.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Walls and Gates](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Walls-and-Gates#unlock-walls-and-gates).

Command name: **`Wall`**. Inspect an existing instance with `!bid Wall` and `!info Wall <BID>`. Place an unlocked copy with `!build Wall`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 250 Food, 100 Gold, 250 Ore, 250 Wood |
| Added base cost per existing copy | 5% |
| Level 1 maximum health | 25 |
| Placement footprint | 1 × 3 base units before rotation |
| Health per further level | +50% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

Controls movement through the town boundary; later levels improve maximum health. It adds no production or profession slots.

At level 2, maximum health is **37**. A 1 → 2 upgrade has a base price of **125 Food, 50 Gold, 125 Ore, 125 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Walls and Gates](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Walls-and-Gates).
