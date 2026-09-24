# Farm

Provides Farmer spaces and a continuing Food target. It is a work target rather than a deposit station.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`Farm`**. Inspect an existing instance with `!bid Farm` and `!info Farm <BID>`. Place an unlocked copy with `!build Farm`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 400 Gold, 4,000 Ore, 4,000 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 20 |
| Placement footprint | 6 × 6 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Farmer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Farmer) capacity: **1 at level 1**, plus **1 per further level**.

At level 2, maximum health is **24**. A 1 → 2 upgrade has a base price of **200 Gold, 2,000 Ore, 2,000 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Farm and Farmer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Farm-and-Farmer).
