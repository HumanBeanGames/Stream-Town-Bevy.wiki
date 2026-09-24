# Windmill

The Gatherer's workplace (also informally called the Gatherer's Hut). Provides Gatherer spaces and Food-work targets.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`Windmill`**. Inspect an existing instance with `!bid Windmill` and `!info Windmill <BID>`. Place an unlocked copy with `!build Windmill`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 400 Gold, 400 Ore, 400 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 25 |
| Placement footprint | 6 × 5 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Gatherer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Gatherer) capacity: **3 at level 1**, plus **2 per further level**.
- Assigned-worker XP: **+5% per level after 1** while this station is completed.

At level 2, maximum health is **30**. A 1 → 2 upgrade has a base price of **200 Gold, 200 Ore, 200 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Windmill and Gatherer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Windmill-and-Gatherer).
