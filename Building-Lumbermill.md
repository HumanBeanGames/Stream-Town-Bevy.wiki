# Lumbermill

Provides Logger spaces and a workplace for tree cutting and Wood delivery.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`Lumbermill`**. Inspect an existing instance with `!bid Lumbermill` and `!info Lumbermill <BID>`. Place an unlocked copy with `!build Lumbermill`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 400 Food, 400 Gold, 400 Ore |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 25 |
| Placement footprint | 7 × 8 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Logger](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Logger) capacity: **3 at level 1**, plus **2 per further level**.
- Assigned-worker XP: **+5% per level after 1** while this station is completed.

At level 2, maximum health is **30**. A 1 → 2 upgrade has a base price of **200 Food, 200 Gold, 200 Ore** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Lumbermill and Logger](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Lumbermill-and-Logger).
